실행 시 각 파일 경계를 복원. 실제 승인 이미지 별도 첨부.
=== FILE: build.py ===
"""Build editable HTML and optional PDF. Usage: python build.py content.json output_prefix."""
import os, argparse,base64,json,mimetypes,re,shutil,subprocess,sys
from pathlib import Path
from jinja2 import Environment,FileSystemLoader,select_autoescape
P=Path(__file__).resolve().parent
ap=argparse.ArgumentParser();ap.add_argument('content');ap.add_argument('output');args=ap.parse_args()
src=Path(args.content).resolve(); out=Path(args.output).resolve(); out.parent.mkdir(parents=True,exist_ok=True)
h=Path(str(out)+'.html'); pdf=Path(str(out)+'.pdf')
if h.exists() or pdf.exists():sys.exit('Output exists; choose a new version prefix.')
d=json.loads(src.read_text(encoding="utf-8-sig")); layout=d.get('layout','A'); d['layout']=layout
names={'A':'halffold-photo','B':'trifold-cfold-photo','C':'trifold-zfold-photo','D':'single-double-page','F':'mobile-bulletin'}
if layout not in names:sys.exit('E/G require custom layout; no automatic template.')
for k in ['church','dept','date_long','time']:
 if not d.get(k):sys.exit('Missing required field: '+k)
for k in ['cover','sermon','verse','next','map','overlay','palette']:d.setdefault(k,{})
for k in ['order','news','people','worship_info','questions','info_cards','contact']:d.setdefault(k,[])
for k,v in {'main1':'#1F2A44','main2':'#CFE3F0','point':'#C9A227','bg':'#F7F9FB','ink':'#1F2A44'}.items():
 d['palette'].setdefault(k,v)
 if not re.fullmatch(r'#[0-9a-fA-F]{6}',d['palette'][k]):sys.exit('Invalid HEX '+k)
d['overlay']={'top':'rgba(0,0,0,.45)','bottom':'rgba(0,0,0,.75)'}
d['cover_photo_position']=d.get('cover_photo_position','center')
if d['cover_photo_position'] not in ['center','center top','center bottom','left center','right center']:d['cover_photo_position']='center'
for k in ['headline','sub']:d['cover'].setdefault(k,'')
d['cover'].setdefault('verses',[])
d['body_pt']=max(9.5,min(15,float(d.get('body_pt',10.5))))
d['cover_ink']='#222222' if sum(int(d['palette']['main1'][i:i+2],16)*w for i,w in [(1,.2126),(3,.7152),(5,.0722)])>165 else '#FFFFFF'
d.setdefault('duplex',True);d.setdefault('print_mode','color');d.setdefault('custom_sections',{})
# Plain text only; migrate simple line breaks from legacy sample. No arbitrary SVG/HTML injection.
def clean(v):
 if isinstance(v,str):return re.sub(r'</?(?:b|span)(?:\s[^>]*)?>','',re.sub(r'<br\s*/?>','\n',v,flags=re.I),flags=re.I)
 if isinstance(v,list):return [clean(x) for x in v]
 if isinstance(v,dict):return {k:clean(x) for k,x in v.items()}
 return v
d=clean(d);d.pop('logo_svg',None)

d.setdefault('church_info',{})
for k in ('pastor','address','phone','website'): d['church_info'].setdefault(k,'')
for k,allowed,default in [('cover_date_align',('left','right'),'right'),('cover_info_align',('left','center','right'),'left'),('cover_info_position',('bottom','middle','top'),'bottom'),('cover_message_align',('left','center','right'),'center')]:
 if d.get(k) not in allowed:d[k]=default
for k,lo,hi,default in [('cover_info_pt',9,11,9.5),('cover_church_pt',10,18,13),('cover_date_pt',8,10,9)]:d[k]=max(lo,min(hi,float(d.get(k,default))))
if not all(d['church_info'].get(k) for k in ('pastor','address','phone')):print('NOTICE: church information incomplete; draft only until confirmed.')
if not d['church_info']['website']:print('NOTICE: confirm website omission.')

def embed(v):
 if not v:return ''
 f=(src.parent/v).resolve()
 if not f.is_file():raise ValueError('Missing image: '+str(f))
 mime=mimetypes.guess_type(f)[0]
 if mime not in ['image/png','image/jpeg','image/webp','image/gif']:raise ValueError('Use PNG/JPEG/WebP/GIF: '+str(f))
 return 'data:'+mime+';base64,'+base64.b64encode(f.read_bytes()).decode()
# Mandatory artwork gate: no silent color-only fallback.
if d.get('cover_type') not in list('ABCDEFGH'):sys.exit('Cover required: choose cover_type A-H.')
if not d.get('cover_photo'):sys.exit('Cover required: supply actual photo or artwork in cover_photo; no color-only output.')
try:
 from PIL import Image,ImageStat,ImageOps
 import io
 image=Image.open((src.parent/d['cover_photo']).resolve()); image.load()
 sample=image.convert('RGB').resize((128,128))
 if max(ImageStat.Stat(sample).stddev)<3:sys.exit('Cover rejected: near-solid image.')
 width=148.5 if layout=='A' else 100 if layout=='B' else 99 if layout in ['C','F'] else 210
 height=210 if layout!='D' else 70
 ppi=min(image.width/(width/25.4),image.height/(height/25.4))
 if ppi<150:print('WARNING: cover effective resolution below 150 ppi:',round(ppi))
 if d['print_mode'] in ['mono','low-ink']:
  image=ImageOps.grayscale(image)
  if d['print_mode']=='low-ink':image=Image.blend(image,Image.new('L',image.size,255),.60)
  buf=io.BytesIO();image.save(buf,format='PNG');d['cover_photo']='data:image/png;base64,'+base64.b64encode(buf.getvalue()).decode()
 else:d['cover_photo']=embed(d['cover_photo'])
except Exception as e:sys.exit('Cover image invalid: '+str(e))
d['logo_image']=embed(d.get('logo_image'))
d['cover_ink']='#FFFFFF' if d['print_mode']=='color' else '#222222' 
from urllib.parse import urlparse
m=d['map']; m['img']=embed(m.get('img')); url=m.get('youtube_url','').strip()
if url:
 u=urlparse(url)
 if u.scheme!='https' or u.hostname not in ('youtube.com','www.youtube.com','m.youtube.com') or not u.path.strip('/'):sys.exit('Provide approved YouTube channel HTTPS URL.')
 try:
  import qrcode,io
  qr=qrcode.QRCode(box_size=10,border=4);qr.add_data(url);qr.make(fit=True)
  buf=io.BytesIO();qr.make_image(fill_color='black',back_color='white').save(buf,format='PNG')
  m['qr']='data:image/png;base64,'+base64.b64encode(buf.getvalue()).decode();m['qr_label']='교회 유튜브 채널'
 except ImportError:sys.exit('QR encoder unavailable: install qrcode or use approved QR workflow.')
else:
 m['qr']=''
 print('NOTICE: YouTube URL missing; confirm omission before final approval.')
if not m['img']:print('NOTICE: map missing; confirm omission before final approval.')
mods={'2':['order'],'3':['sermon'],'4':['apply','next'],'5':['news'],'6':['people']}
if layout=='A':mods={'2':['order','next'],'3':['sermon','apply'],'4':['news','people']}
if layout=='C':mods['5'],mods['6']=mods['6'],mods['5']
if layout=='D':mods={'1':['order','sermon','apply']+([] if d['duplex'] else ['next','news','people']),'2':['next','news','people']}
d.setdefault('panel_modules',mods)
required={'A':['2','3','4'],'B':['2','3','4','5','6'],'C':['2','3','4','5','6'],'D':['1','2'] if d['duplex'] else ['1'],'F':['2','3','4','5','6']}[layout]
if any(k not in d['panel_modules'] for k in required):sys.exit('panel_modules missing panel')
html=Environment(loader=FileSystemLoader(P),autoescape=select_autoescape(['html'])).get_template(names[layout]+'.html').render(**d);h.write_text(html,encoding="utf-8")
print('HTML:',h)
if os.environ.get('BULLETIN_ENGINE')=='html':sys.exit(0)
if layout=='F':print('Mobile HTML ready; print PDF not generated.');sys.exit(0)
candidates=['chromium','google-chrome','chromium-browser','chrome','msedge']
for root in [os.environ.get('PROGRAMFILES'),os.environ.get('PROGRAMFILES(X86)'),os.environ.get('LOCALAPPDATA')]:
 if root:
  candidates.extend(str(Path(root)/x) for x in ['Google/Chrome/Application/chrome.exe','Microsoft/Edge/Application/msedge.exe'])
candidates.extend(['/Applications/Google Chrome.app/Contents/MacOS/Google Chrome','/Applications/Microsoft Edge.app/Contents/MacOS/Microsoft Edge'])
for exe in ([] if __import__('os').environ.get('BULLETIN_ENGINE')=='weasyprint' else candidates):
 if shutil.which(exe) or Path(exe).is_file():
  try:
   subprocess.run([exe,'--headless','--no-sandbox','--disable-gpu','--no-pdf-header-footer',f'--print-to-pdf={pdf}',h.as_uri()],check=True,timeout=60,stdout=subprocess.DEVNULL,stderr=subprocess.DEVNULL);break
  except Exception as e:print('Chrome failed:',e)
if not pdf.exists():
 try:
  from weasyprint import HTML
  HTML(filename=str(h)).write_pdf(str(pdf))
 except Exception as e:print('PDF unavailable:',e)
if pdf.exists():
 print('PDF draft:',pdf)
 if shutil.which('pdftoppm'):subprocess.run(['pdftoppm','-r','90','-png',str(pdf),str(out)+'_preview'],check=True)
 if shutil.which('pdfinfo'):subprocess.run(['pdfinfo',str(pdf)],check=True)
 print('Inspect all pages for overflow, fonts, fold and contrast before approval.')
else:print('HTML only: browser print, actual size 100%, CSS page size, background on, headers off.')

=== END FILE ===
=== FILE: bulletin-base.html ===
<!doctype html><html lang="ko"><head><meta charset="utf-8"><title>{{ church }} {{ dept }}</title><style>
@page {size: {{ 'A4 portrait' if layout in ['D','F'] else 'A4 landscape' }};margin:0} *{box-sizing:border-box} body{margin:0;font-family:"Pretendard","Noto Sans CJK KR","Noto Sans KR","Malgun Gothic","Apple SD Gothic Neo",sans-serif;font-size:{{ body_pt }}pt;line-height:1.45;color:#262626} .sheet{display:flex;width:{{ 210 if layout in ['D','F'] else 297 }}mm;height:{{ 297 if layout in ['D','F'] else 210 }}mm;break-after:page;page-break-after:always} .sheet:last-child{break-after:auto;page-break-after:auto} .panel{position:relative;flex:none;padding:10mm 8mm;min-width:0;overflow-wrap:anywhere;display:flex;flex-direction:column;gap:4mm} .panel>section{flex:none} h2{font-size:13pt;margin:0 0 2mm;color:var(--ink);border-bottom:1px solid var(--main2);padding-bottom:1mm} h3{font-size:15pt;margin:0;color:var(--ink)} p{margin:0 0 2mm;white-space:pre-line} ol{margin:0;padding-left:5mm} li{margin-bottom:2mm;white-space:pre-line} table{width:100%;border-collapse:collapse;table-layout:fixed} td{padding:1.5mm .7mm;border-bottom:1px solid #ddd;vertical-align:top;overflow-wrap:anywhere} td:first-child{width:28%;font-weight:700} td:nth-child(2){text-align:center} td:last-child{width:28%;text-align:right} .meta{font-size:9.5pt;color:#555} .verse{padding:3mm;background:var(--bg);border-left:2px solid var(--main2)} .people{display:grid;grid-template-columns:25% 1fr;gap:1mm 2mm} .people b{color:var(--ink)} .mapimg{max-width:100%;max-height:35mm;object-fit:contain} .qr{width:25mm;height:25mm;object-fit:contain} .cover{padding:0;overflow:hidden;color:var(--coverink);background:var(--main1)} .photo,.ov,.nophoto{position:absolute;top:0;right:0;bottom:0;left:0} .photo{background-size:cover;background-position:{{ cover_photo_position or 'center' }}} .ov{background:linear-gradient(180deg,var(--ovtop),transparent 35%,rgba(0,0,0,.55) 70%,rgba(0,0,0,.75))}  .inner{position:absolute;top:0;left:0;right:0;bottom:0;display:flex;flex-direction:column;padding:10mm 8mm} .logo{display:flex;gap:2mm;align-items:center}.logoimg{max-width:25mm;max-height:15mm}.word{font-size:14pt;font-weight:800}.sub,.cv-label,.cv-season,.cv-ref,.cv-place,.cv-verse,.cv-contact,.cv-motto{font-size:10pt;margin-top:2mm;white-space:pre-line}.cv-bottom{position:absolute;bottom:12mm;left:8mm;right:8mm}.cv-title{font-size:{{ 24 if layout in ['B','C'] else 30 }}pt;font-weight:800;line-height:1.2;white-space:pre-line;margin:4mm 0}.cv-rule{width:16mm;height:1mm;background:var(--point);margin:4mm 0}.cv-date{font-weight:700}.credit{position:absolute;bottom:2mm;right:4mm;font-size:7pt}.foot{margin-top:auto;font-size:8.5pt;color:#555;border-top:1px solid #ddd;padding-top:2mm}.panel{height:100%} .mono .cover,.mono .nophoto{background:white;color:#222}.mono .photo{display:block;opacity:.45}.mono .ov{background:linear-gradient(180deg,rgba(255,255,255,.65),transparent 35%,rgba(255,255,255,.95) 75%)}.mono .cover{border:1px solid #ddd} .mono h2,.mono h3,.mono .people b{color:#222}.mono .verse{background:#f4f4f4}.mono .cv-rule{background:#555} @media screen{body{background:#ddd}.sheet{margin:8px auto;background:white}} @media print{body{background:white;-webkit-print-color-adjust:exact;print-color-adjust:exact}.sheet{margin:0}}
.cover-date{position:absolute;top:7mm;left:8mm;right:8mm;font-size:{{ cover_date_pt }}pt}.cover-message{position:absolute;top:29%;left:8mm;right:8mm;white-space:pre-line}.cover-info{position:absolute;left:8mm;right:8mm;font-size:{{ cover_info_pt }}pt;line-height:1.4;overflow-wrap:anywhere}.cover-info.pos-bottom{bottom:9mm}.cover-info.pos-middle{bottom:25%;background:rgba(0,0,0,.35);padding:2mm}.cover-info.pos-top{top:18mm}.cover:has(.pos-top) .cover-message{top:55%}.cover:has(.pos-middle) .cover-message{top:15%}.church-name{font-size:{{ cover_church_pt }}pt;font-weight:600}.compact-cover{height:70mm!important;width:100%!important;flex:none}.compact-cover .cover-message{top:22%;left:5mm;right:48%;text-align:left!important}.compact-cover .cv-title{font-size:16pt}.compact-cover .cover-info{left:53%;right:5mm;bottom:4mm;top:auto}.compact-cover .cover-date{top:3mm}.mobile .cover{min-height:520px!important}</style></head><body class="{{ 'mono' if print_mode in ['mono','low-ink'] else '' }}" style="--main1:{{ palette.main1 }};--main2:{{ palette.main2 }};--point:{{ palette.point }};--bg:{{ palette.bg }};--ink:{{ palette.ink }};--coverink:{{ cover_ink }};--ovtop:{{ overlay.top }};--ovbottom:{{ overlay.bottom }}">
{% macro orderblock() %}{% if order %}<section><h2>예배 순서</h2><table>{% for o in order %}<tr><td>{{ o.k }}</td><td>{{ o.c }}</td><td>{{ o.p }}</td></tr>{% endfor %}</table>{% if order_note %}<p class="meta">{{ order_note }}</p>{% endif %}</section>{% endif %}{% if verse.text %}<section class="verse"><h2>오늘의 말씀</h2><p>{{ verse.text }}</p><p class="meta">{{ verse.ref }}</p></section>{% endif %}{% endmacro %}
{% macro nextblock() %}{% if next.rows %}<section><h2>다음 주 섬기는 이들</h2><p class="meta">{{ next.label }}</p><table>{% for o in next.rows %}<tr><td>{{ o.k }}</td><td></td><td>{{ o.p }}</td></tr>{% endfor %}</table></section>{% endif %}{% endmacro %}
{% macro sermonblock() %}<section><h2>이주의 말씀</h2><h3>{{ sermon.title }}</h3><p class="meta">{{ sermon.ref }}{% if sermon.preacher %} · {{ sermon.preacher }}{% endif %}</p>{% if sermon.summary %}<p>{{ sermon.summary }}</p>{% endif %}</section>{% endmacro %}
{% macro applyblock() %}{% if questions %}<section><h2>생각해 보기</h2><ol>{% for q in questions %}<li>{{ q }}</li>{% endfor %}</ol></section>{% endif %}{% if prayer %}<section><h2>함께 드리는 기도</h2><p>{{ prayer }}</p></section>{% endif %}{% endmacro %}
{% macro newsblock() %}{% if news %}<section><h2>교회 소식</h2><ol>{% for n in news %}<li>{{ n }}</li>{% endfor %}</ol></section>{% endif %}{% for c in info_cards %}<section><h2>{{ c.title }}</h2><p>{{ c.body }}</p></section>{% endfor %}{% endmacro %}
{% macro peopleblock() %}{% for label,rows in [('섬기는 이들',people),('예배 안내',worship_info)] %}{% if rows %}<section><h2>{{ label }}</h2><div class="people">{% for o in rows %}<b>{{ o.role }}</b><span>{{ o.names }}</span>{% endfor %}</div></section>{% endif %}{% endfor %}{% if map.img or map.qr or map.note %}<section><h2>오시는 길 및 연결 안내</h2>{% if map.img %}<img class="mapimg" src="{{ map.img }}" alt="약도">{% endif %}{% if map.qr %}<a href="{{ map.youtube_url }}"><img class="qr" src="{{ map.qr }}" alt="교회 유튜브 채널 QR"></a><p class="meta"><a href="{{ map.youtube_url }}">{{ map.qr_label }}</a></p>{% endif %}<p class="meta">{{ map.note }}</p></section>{% endif %}{% endmacro %}
{% macro customblock(id) %}{% for c in custom_sections.get(id,[]) %}<section><h2>{{ c.title }}</h2><p>{{ c.body }}</p></section>{% endfor %}{% endmacro %}
{% macro panel(id,width) %}<div class="panel" style="width:{{ width }}mm" data-panel="{{ id }}">{% if layout=='D' and id=='1' %}{{ coverpanel(194,true) }}{% endif %}{% for module in panel_modules[id] %}{% if module=='order' %}{{ orderblock() }}{% elif module=='next' %}{{ nextblock() }}{% elif module=='sermon' %}{{ sermonblock() }}{% elif module=='apply' %}{{ applyblock() }}{% elif module=='news' %}{{ newsblock() }}{% elif module=='people' %}{{ peopleblock() }}{% endif %}{% endfor %}{{ customblock(id) }}<div class="foot">{{ church }} · {{ date_short }} · {{ id }}</div></div>{% endmacro %}
{% macro coverpanel(width, compact=false) %}<div class="panel cover{% if compact %} compact-cover{% endif %}" style="width:{{ width }}mm" data-panel="1"><div class="photo" style="background-image:url('{{ cover_photo }}')"></div><div class="ov"></div><div class="cover-date" style="text-align:{{ cover_date_align }}">{{ date_short or date_long }}</div><div class="cover-message" style="text-align:{{ cover_message_align }}">{% if cover.headline %}<div class="cv-title">{{ cover.headline }}</div>{% endif %}{% if cover.sub %}<div>{{ cover.sub }}</div>{% endif %}{% for v in cover.verses %}<div class="cv-verse">{{ v.text }} ({{ v.ref }})</div>{% endfor %}</div><div class="cover-info pos-{{ cover_info_position }}" style="text-align:{{ cover_info_align }}">{% if logo_image %}<img class="logoimg" src="{{ logo_image }}" alt="교회 로고">{% endif %}<div class="church-name">{{ church }}</div>{% if dept_short %}<div>{{ dept_short }}</div>{% endif %}{% if church_info.pastor %}<div>담임목사 {{ church_info.pastor }}</div>{% endif %}{% if church_info.address %}<div>{{ church_info.address }}</div>{% endif %}{% if church_info.phone %}<div>{{ church_info.phone }}</div>{% endif %}{% if church_info.website %}<div>{{ church_info.website }}</div>{% endif %}</div>{% if cover_credit %}<div class="credit">{{ cover_credit }}</div>{% endif %}</div>{% endmacro %}
{% if layout=='A' %}<div class="sheet">{{ panel('4',148.5) }}{{ coverpanel(148.5) }}</div><div class="sheet">{{ panel('2',148.5) }}{{ panel('3',148.5) }}</div>{% elif layout in ['B','C'] %}<div class="sheet">{{ panel('5',97 if layout=='B' else 99) }}{{ panel('6',100 if layout=='B' else 99) }}{{ coverpanel(100 if layout=='B' else 99) }}</div><div class="sheet">{{ panel('2',100 if layout=='B' else 99) }}{{ panel('3',100 if layout=='B' else 99) }}{{ panel('4',97 if layout=='B' else 99) }}</div>{% elif layout=='D' %}<div class="sheet">{{ panel('1',210) }}</div>{% if duplex %}<div class="sheet">{{ panel('2',210) }}</div>{% endif %}{% else %}<div class="mobile">{{ coverpanel(99) }}{% for id in ['2','3','4','5','6'] %}{{ panel(id,99) }}{% endfor %}</div><style>.mobile{max-width:480px;margin:auto;background:white}.mobile .panel{width:100%!important;height:auto;min-height:0;padding:20px}.mobile .cover{min-height:440px}.mobile .inner{min-height:400px;position:relative}.mobile .cv-bottom{position:relative;bottom:auto;left:auto;right:auto;margin-top:auto}.mobile .foot{margin-top:10px}@media print{.mobile .panel{break-inside:avoid}}</style>{% endif %}</body></html>

=== END FILE ===
=== FILE: content-example.json ===
{
  "church": "새빛교회",
  "dept": "청소년부 LIGHT",
  "dept_short": "청소년부",
  "denomination": "○○교단",
  "palette": {
    "main1": "#4B2C6F",
    "main2": "#7B5BA6",
    "point": "#F2C14E",
    "bg": "#D8CDE8",
    "ink": "#4B2C6F"
  },
  "overlay": {
    "top": "rgba(75,44,111,.45)",
    "bottom": "rgba(75,44,111,.70)"
  },
  "cover_photo": "example-cover-art.jpg",
  "cover_photo_position": "center top",
  "cover_credit": "교육용 그래픽 아트",
  "logo_word": "LIGHT Youth",
  "season_label": "ADVENT · I",
  "season_name": "대림절 첫째 주일",
  "season_theme": "기다림과 소망",
  "date_long": "2026년 11월 29일 주일",
  "date_short": "2026. 11. 29.",
  "time": "오전 11시",
  "place": "교육관 2층 청소년부실",
  "cover": {
    "headline": "빛으로\n살아가는 우리",
    "sub": "(연간 주제 문구)",
    "verses": []
  },
  "contact": [],
  "motto": null,
  "sermon": {
    "title": "기다림과 소망",
    "title_cover": "(설교 제목)",
    "ref": "이사야 40:28–31",
    "preacher": "○○○ 목사",
    "summary": ""
  },
  "questions": [],
  "prayer": "",
  "order": [
    {
      "k": "대표기도",
      "c": "",
      "p": "○○○ 선생님"
    },
    {
      "k": "성경봉독",
      "c": "(성경 본문)",
      "p": "다같이"
    },
    {
      "k": "설교",
      "c": "(설교 제목)",
      "p": "○○○ 목사"
    },
    {
      "k": "결단찬양",
      "c": "(곡명)",
      "p": "다같이"
    },
    {
      "k": "축도",
      "c": "",
      "p": "○○○ 목사"
    },
    {
      "k": "광고",
      "c": "",
      "p": "○○○ 학생총무"
    }
  ],
  "order_note": "",
  "verse": {},
  "next": {
    "label": "12월 6일 · 대림절 둘째 주일",
    "rows": [
      {
        "k": "대표기도",
        "p": "○○○ 선생님"
      },
      {
        "k": "성경봉독",
        "p": "다같이"
      }
    ]
  },
  "news": [
    "교육용 가상 광고 — 실제 사용 전 교체하세요."
  ],
  "info_cards": [],
  "people": [
    {
      "role": "담임목사",
      "names": "○○○ 목사"
    },
    {
      "role": "담당교역자",
      "names": "○○○ 목사"
    },
    {
      "role": "부장",
      "names": "○○○ 장로"
    },
    {
      "role": "교사",
      "names": "○○○ · ○○○ · ○○○"
    },
    {
      "role": "학생임원",
      "names": "회장 ○○○ · 총무 ○○○"
    }
  ],
  "worship_info": [
    {
      "role": "시간",
      "names": "주일 오전 11시"
    },
    {
      "role": "장소",
      "names": "교육관 2층 청소년부실"
    }
  ],
  "map": {
    "img": "",
    "qr": "",
    "qr_label": "",
    "youtube_url": "",
    "note": ""
  },
  "layout": "A",
  "duplex": true,
  "body_pt": 10.5,
  "print_mode": "color",
  "logo_image": "",
  "custom_sections": {},
  "cover_type": "F",
  "church_info": {
    "pastor": "예시 목사",
    "address": "교육용 가상 주소",
    "phone": "교육용 예시 번호",
    "website": ""
  },
  "cover_date_align": "right",
  "cover_info_align": "left",
  "cover_info_position": "bottom"
}
=== END FILE ===
=== FILE: halffold-photo.html ===
{% include "bulletin-base.html" %}

=== END FILE ===
=== FILE: mobile-bulletin.html ===
{% include "bulletin-base.html" %}

=== END FILE ===
=== FILE: requirements.txt ===
Jinja2
Pillow
qrcode[pil]

=== END FILE ===
=== FILE: run.bat ===
@echo off
cd /d "%~dp0"
.venv\Scripts\python.exe build.py "%~1" "%~2"
pause

=== END FILE ===
=== FILE: run.command ===
#!/bin/sh
cd "$(dirname "$0")"
.venv/bin/python build.py "$1" "$2"

=== END FILE ===
=== FILE: setup.bat ===
@echo off
cd /d "%~dp0"
py -3 -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
pause

=== END FILE ===
=== FILE: setup.command ===
#!/bin/sh
cd "$(dirname "$0")"
python3 -m venv .venv && .venv/bin/python -m pip install -r requirements.txt

=== END FILE ===
=== FILE: single-double-page.html ===
{% include "bulletin-base.html" %}

=== END FILE ===
=== FILE: trifold-cfold-photo.html ===
{% include "bulletin-base.html" %}

=== END FILE ===
=== FILE: trifold-zfold-photo.html ===
{% include "bulletin-base.html" %}

=== END FILE ===