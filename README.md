<title>Selamat Ulang Tahun 17</title>
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Archivo:wght@500;700;800&display=swap">
<style>
/* Layout: fixed WebGL voxel world; tall spacer drives an isometric camera along a diagonal path. */
:root{
  --bg:#060606; --gray:#4b4b4b; --red:#e03a1e; --yellow:#f0cf1d; --green:#4aaa3a; --blue:#3b94d4;
  --ink:#ffffff; --mute:#767676; --dot:#1c1c1c;
  --display:'Archivo','Helvetica Neue',Arial,sans-serif;
  color-scheme:dark;
}
*{box-sizing:border-box}
html,body{margin:0;background:var(--bg);color:var(--ink);font-family:var(--display)}
html.locked,html.locked body{overflow:hidden;height:100%}
body{padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px));
  background-color:var(--bg);
  background-image:radial-gradient(var(--dot) 1.1px,transparent 1.4px);background-size:5px 5px}
#gl{position:fixed;left:0;top:0;width:100%;height:100%;display:block;z-index:0;touch-action:none;pointer-events:none}
#spacer{width:1px;height:100vh;pointer-events:none}
#intro{position:fixed;inset:0;z-index:5;cursor:pointer;transition:opacity .9s ease;
  padding-left:max(16px,env(safe-area-inset-left,0px));padding-right:max(16px,env(safe-area-inset-right,0px));
  padding-bottom:max(22px,env(safe-area-inset-bottom,0px));display:flex;flex-direction:column;justify-content:flex-end;gap:6px;
  -webkit-tap-highlight-color:transparent;background:transparent;border:0;text-align:left;color:var(--mute);font:500 12px/1.5 var(--display);letter-spacing:.04em}
#intro.gone{opacity:0;pointer-events:none}
#intro .tap{color:#cfcfcf;font-weight:700;letter-spacing:.14em;text-transform:uppercase;font-size:12px;animation:blink 1.4s steps(2,jump-none) infinite}
@keyframes blink{50%{opacity:.25}}
#load{position:fixed;inset:0;z-index:9;display:grid;place-items:center;background:var(--bg);color:var(--mute);font:700 12px var(--display);letter-spacing:.2em;text-transform:uppercase;transition:opacity .5s}
#load.gone{opacity:0;pointer-events:none}
#menu{position:fixed;z-index:6;left:max(16px,env(safe-area-inset-left,0px));top:calc(env(safe-area-inset-top,0px) + 18px);
  display:flex;flex-direction:column;align-items:flex-start;gap:14px;opacity:0;pointer-events:none;transition:opacity .8s .4s}
#menu.on{opacity:1;pointer-events:auto}
#snd{all:unset;cursor:pointer;display:grid;gap:6px;width:34px;padding:6px 0;-webkit-tap-highlight-color:transparent}
#snd:focus-visible{outline:2px solid var(--yellow);outline-offset:4px}
#snd i{display:block;height:2px;background:#fff;transition:transform .2s}
#snd i:nth-child(2){background:linear-gradient(90deg,#fff 70%,var(--blue) 70%)}
#snd.off i{opacity:.35}
#menu .lab{writing-mode:vertical-rl;font:600 11px/1.3 var(--display);letter-spacing:.08em;color:var(--mute);margin-left:11px}
#hint{position:fixed;z-index:6;left:0;right:0;bottom:calc(env(safe-area-inset-bottom,0px) + 22px);text-align:center;font:700 11px var(--display);letter-spacing:.26em;text-transform:uppercase;color:#9a9a9a;opacity:0;transition:opacity .8s;pointer-events:none}
#hint.on{opacity:1}
@media (prefers-reduced-motion:reduce){#intro .tap{animation:none}}
</style>
<canvas id="gl" aria-label="Dunia voxel isometrik ucapan ulang tahun ke-17"></canvas>
<div id="spacer"></div>
<button id="intro" type="button" aria-label="Ketuk untuk mulai"><span>Situs ini memutar musik.</span><span class="tap">Ketuk layar untuk mulai &#9654;</span></button>
<div id="menu"><button id="snd" type="button" aria-label="Nyalakan atau matikan musik"><i></i><i></i><i></i></button><div class="lab">Selamat Ulang Tahun ke-17</div></div>
<div id="hint">Gulir ke bawah</div>
<div id="load">Memuat dunia piksel</div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
(function(){
'use strict';
/* ---------- math / helpers ---------- */
var TH=-35*Math.PI/180, CT=Math.cos(TH), ST=Math.sin(TH);
function W(u,s){return [u*CT+s*ST, -u*ST+s*CT];}
function sOf(x,z){return x*ST+z*CT;}
function rng(a){return function(){a|=0;a=a+0x6D2B79F5|0;var t=Math.imul(a^a>>>15,1|a);t=t+Math.imul(t^t>>>7,61|t)^t;return((t^t>>>14)>>>0)/4294967296;};}
var R=rng(2009);
var RED=0xe03a1e,YEL=0xf0cf1d,GRN=0x4aaa3a,BLU=0x3b94d4,WHT=0xf2f2f2;
var PAL=[RED,YEL,GRN,BLU];
function pick(a){return a[(R()*a.length)|0];}
var SKIN=0xe8b98a;

/* ---------- renderer / scene ---------- */
var cv=document.getElementById('gl');
var renderer=new THREE.WebGLRenderer({canvas:cv,antialias:true,alpha:true,powerPreference:'high-performance'});
renderer.setPixelRatio(Math.min(window.devicePixelRatio||1,2));
renderer.setClearColor(0x000000,0);
var scene=new THREE.Scene();
scene.add(new THREE.AmbientLight(0xffffff,0.62));
var sun=new THREE.DirectionalLight(0xffffff,0.78);sun.position.set(-0.5,1,0.3);scene.add(sun);
var camera=new THREE.OrthographicCamera(-30,30,60,-60,1,900);

/* ---------- voxel lists ---------- */
function VL(){this.p=[];}
VL.prototype.add=function(x,y,z,c){this.p.push(x,y,z,c);};
function box(vl,x,y,z,w,h,d,c){for(var i=0;i<w;i++)for(var j=0;j<h;j++)for(var k=0;k<d;k++)vl.add(x+i,y+j,z+k,c);}
var GEO=new THREE.BoxGeometry(1,1,1);
var MAT=new THREE.MeshLambertMaterial({color:0xffffff});
var dummy=new THREE.Object3D(), col=new THREE.Color();
function hash(x,y,z){var h=(x*73856093)^(y*19349663)^(z*83492791);h=(h^(h>>>13))*1274126177;return ((h^(h>>>16))>>>0)/4294967296;}
function toMesh(vl,jit){
  var n=vl.p.length/4,m=new THREE.InstancedMesh(GEO,MAT,Math.max(n,1));
  for(var i=0;i<n;i++){
    var x=vl.p[i*4],y=vl.p[i*4+1],z=vl.p[i*4+2],c=vl.p[i*4+3];
    dummy.position.set(x+.5,y+.5,z+.5);dummy.scale.setScalar(1);dummy.updateMatrix();m.setMatrixAt(i,dummy.matrix);
    col.setHex(c);var j=1+((hash(x,y,z)-.5)*(jit==null?.1:jit));col.r*=j;col.g*=j;col.b*=j;m.setColorAt(i,col);
  }
  m.count=n;m.instanceMatrix.needsUpdate=true;if(m.instanceColor)m.instanceColor.needsUpdate=true;m.frustumCulled=false;return m;
}
function sprite(vl,rows,pal,x,y,z,o){
  o=o||{};var s=o.s||1,t=o.t||2,fl=o.flip,H=rows.length,Wd=rows[0].length;
  for(var r=0;r<H;r++)for(var c=0;c<Wd;c++){
    var ch=rows[r][c];if(ch==='.')continue;var cc=pal[ch];if(cc==null)continue;
    var cx=fl?(Wd-1-c):c;box(vl,x+cx*s,y+(H-1-r)*s,z,s,s,t,cc);
  }
}
var statics=new VL(), anims=[];
function addAnim(vl,wx,wy,wz,fn,jit){
  var m=toMesh(vl,jit);m.position.set(wx,wy,wz);scene.add(m);
  anims.push({m:m,s:sOf(wx,wz),fn:fn,bx:wx,by:wy,bz:wz});return m;
}
/* particle emitters: n cubes, per-frame matrices */
function emitter(n,cx,cy,cz,colors,step,jitter){
  var m=new THREE.InstancedMesh(GEO,MAT,n),P=[];
  for(var i=0;i<n;i++){col.setHex(colors[i%colors.length]);m.setColorAt(i,col);P.push({a:R()*6.283,b:R()*2-1,ph:R(),sp:.7+R()*.6,r:R()});}
  m.frustumCulled=false;m.position.set(cx,cy,cz);scene.add(m);
  anims.push({m:m,s:sOf(cx,cz),bx:cx,by:cy,bz:cz,fn:function(t){
    for(var i=0;i<n;i++){var p=P[i];step(dummy,p,(t*.28*p.sp*(jitter||1)+p.ph)%1,i);dummy.updateMatrix();m.setMatrixAt(i,dummy.matrix);}
    m.instanceMatrix.needsUpdate=true;}});
  return m;
}
function fireworks(cx,cy,cz,R0,colors,count){
  return emitter(count||70,cx,cy,cz,colors,function(d,p,tt){
    var rr=R0*(1-Math.pow(1-tt,2.2)),ca=Math.sqrt(1-p.b*p.b);
    d.position.set(Math.cos(p.a)*ca*rr,p.b*rr-tt*tt*R0*.5,Math.sin(p.a)*ca*rr);
    d.scale.setScalar(Math.max(.001,(tt<.85?1:(1-tt)/.15)*(1.6-tt)));
  },.9);
}

/* ---------- pixel font 5x7 ---------- */
var F={A:'0E1111 1F1111 11'.replace(/ /g,''),};
function G(s){var a=[];for(var i=0;i<14;i+=2)a.push(parseInt(s.substr(i,2),16));return a;}
var FONT={
'A':G('0E11111F111111'),'B':G('1E11111E11111E'),'C':G('0E11101010110E'),'D':G('1C12111111121C'),'E':G('1F10101E10101F'),
'F':G('1F10101E101010'),'G':G('0E1110171111 0F'.replace(/ /g,'')),'H':G('1111111F111111'),'I':G('0E0404040404 0E'.replace(/ /g,'')),
'J':G('0702020202120C'),'K':G('11121418141211'),'L':G('1010101010101F'),'M':G('111B1515111111'),'N':G('11191513111111'),
'O':G('0E1111111111 0E'.replace(/ /g,'')),'P':G('1E11111E101010'),'Q':G('0E11111115120D'),'R':G('1E11111E141211'),
'S':G('0F10100E01011E'),'T':G('1F040404040404'),'U':G('1111111111110E'),'V':G('1111111111 0A04'.replace(/ /g,'')),
'W':G('1111111515150A'),'X':G('1111 0A040A1111'.replace(/ /g,'')),'Y':G('1111 0A04040404'.replace(/ /g,'')),'Z':G('1F010204081 01F'.replace(/ /g,'')),
'0':G('0E1113151911 0E'.replace(/ /g,'')),'1':G('040C0404040 40E'.replace(/ /g,'')),'2':G('0E1101020408 1F'.replace(/ /g,'')),
'3':G('1F0204020111 0E'.replace(/ /g,'')),'4':G('02060A121F0202'),'5':G('1F101E010111 0E'.replace(/ /g,'')),
'6':G('0608101E11110E'),'7':G('1F01020408 0808'.replace(/ /g,'')),'8':G('0E11110E11110E'),'9':G('0E11110F01020C'),
',':G('000000000C0408'),'.':G('00000000000C0C'),'"':G('0A0A0000000000'),"'":G('04040800000000'),
'-':G('0000001F000000'),'!':G('04040404040004'),'?':G('0E1101020400 04'.replace(/ /g,'')),' ':G('00000000000000')
};
function glyphW(ch){return ch===' '?3:(ch==='I'||ch==='.'||ch===','||ch==="'"||ch==='!'||ch==='"')?4:6;}
function strW(str,sc){var w=0;for(var i=0;i<str.length;i++)w+=glyphW(str[i])*sc;return w;}
/* draw text flat on ground. rows go +z, columns +x. returns width */
function drawText(vl,str,x0,z0,sc,color,o){
  o=o||{};var cx=0,hh=o.h||1,y0=o.y||0,spk=o.speck||0;
  for(var i=0;i<str.length;i++){
    var ch=str[i],g=FONT[ch];
    if(g&&ch!==' '){
      for(var r=0;r<7;r++)for(var c=0;c<5;c++)if(g[r]&(16>>c)){
        var cc=(spk&&R()<spk)?pick(PAL):color;
        box(vl,Math.round(x0+cx+c*sc),y0,Math.round(z0+r*sc),sc,hh,sc,cc);
      }
    }
    cx+=glyphW(ch)*sc;
  }
  return cx;
}
/* text standing on a wall face (+z side): columns +x, rows downward */
function wallText(vl,str,x0,y0,z,sc,color){
  var cx=0;for(var i=0;i<str.length;i++){var ch=str[i],g=FONT[ch];
    if(g&&ch!==' ')for(var r=0;r<7;r++)for(var c=0;c<5;c++)if(g[r]&(16>>c))box(vl,x0+cx+c*sc,y0-r*sc,z,sc,sc,1,color);
    cx+=glyphW(ch)*sc;}
  return cx;
}
window.__V={THREE:THREE,W:W,sOf:sOf,R:R,pick:pick,PAL:PAL,RED:RED,YEL:YEL,GRN:GRN,BLU:BLU,WHT:WHT,SKIN:SKIN,renderer:renderer,scene:scene,camera:camera,
  VL:VL,box:box,toMesh:toMesh,sprite:sprite,statics:statics,anims:anims,addAnim:addAnim,emitter:emitter,fireworks:fireworks,
  FONT:FONT,strW:strW,drawText:drawText,wallText:wallText,TH:TH,CT:CT,ST:ST,rng:rng};
})();
(function(){
'use strict';
var V=window.__V,THREE=V.THREE,W=V.W,R=V.R,pick=V.pick,PAL=V.PAL,box=V.box,S=V.statics,sprite=V.sprite,addAnim=V.addAnim,sOf=V.sOf;
var RED=V.RED,YEL=V.YEL,GRN=V.GRN,BLU=V.BLU,WHT=V.WHT,SKIN=V.SKIN,FONT=V.FONT,drawText=V.drawText,wallText=V.wallText;
var GRAY=0x4d4d4d,TXT=0xb2b2b2,GREENS=[0x3aa03a,0x56c04a,0x2f8a30];
function wp(u,s){var p=W(u,s);return [Math.round(p[0]),Math.round(p[1])];}

/* ---------- logo: frame + SELAMAT / ULANG / TAHUN ---------- */
(function(){
  box(S,-23,0,-15,46,3,2,GRAY);box(S,-23,0,13,46,3,2,GRAY);box(S,-23,0,-13,2,3,26,GRAY);box(S,21,0,-13,2,3,26,GRAY);
  var L=['SELAMAT','ULANG','TAHUN'];
  for(var i=0;i<3;i++){var w=V.strW(L[i],1)-1;
    var gcol=[];drawText(S,L[i],Math.round(-w/2),-12+i*9,1,GRAY,{h:2,speck:.1});}
})();

/* ---------- title plane (white text lying on the ground) ---------- */
var titleCanvas=document.createElement('canvas');titleCanvas.width=1024;titleCanvas.height=512;
var titleTex=new THREE.CanvasTexture(titleCanvas);titleTex.anisotropy=4;
function paintTitle(){
  var c=titleCanvas.getContext('2d');c.clearRect(0,0,1024,512);
  c.fillStyle='#fff';c.font='700 92px Archivo,Helvetica,Arial,sans-serif';c.textBaseline='alphabetic';
  c.fillText('Selamat',132,150);c.fillText('Ulang Tahun',132,248);c.fillText('ke-17',132,346);
  c.fillStyle='#5a5a5a';c.font='700 30px Archivo,Helvetica,Arial,sans-serif';
  if('letterSpacing' in c)c.letterSpacing='5px';c.textAlign='right';c.fillText('Sejak 2009',892,346);
  titleTex.needsUpdate=true;
}
paintTitle();
if(document.fonts&&document.fonts.load){document.fonts.load('700 92px Archivo').then(paintTitle).catch(function(){});}
var tp=new THREE.Mesh(new THREE.PlaneGeometry(62,31),new THREE.MeshBasicMaterial({map:titleTex,transparent:true,depthWrite:false}));
tp.rotation.x=-Math.PI/2;tp.position.set(0,0.2,32);V.scene.add(tp);

/* ---------- props ---------- */
function tree(vl,x,z,h){h=h||4+((R()*4)|0);box(vl,x,0,z,1,h,1,0x7a4a22);var r=2+((R()*1.3)|0),cy=h;
  for(var i=-r;i<=r;i++)for(var j=0;j<=r+1;j++)for(var k=-r;k<=r;k++){if(i*i+k*k+(j-1)*(j-1)<=r*r+1&&R()<.9)vl.add(x+i,cy+j-1,z+k,pick(GREENS));}}
function flower(vl,x,z){var h=1+((R()*2)|0);box(vl,x,0,z,1,h,1,0x2f8a30);vl.add(x,h,z,pick([RED,YEL,BLU,WHT,0xf06aa0]));}
function grass(vl,x,z){vl.add(x,0,z,pick(GREENS));if(R()<.5)vl.add(x,1,z,pick(GREENS));}
function person(vl,x,z,c,up){box(vl,x,0,z,1,2,1,0x2a3f8f);box(vl,x,2,z,1,2,1,c);vl.add(x,4,z,SKIN);
  vl.add(x-1,up?4:3,z,c);vl.add(x+1,up?4:3,z,c);if(up){vl.add(x-1,5,z,SKIN);vl.add(x+1,5,z,SKIN);}}
function cactus(vl,x,z,h){box(vl,x,0,z,2,h,2,0x3aa03a);box(vl,x-2,h-4,z,2,1,2,0x3aa03a);box(vl,x-2,h-4,z,1,3,2,0x3aa03a);box(vl,x+2,h-6,z,2,1,2,0x3aa03a);box(vl,x+3,h-6,z,1,3,2,0x3aa03a);}
function pond(vl,cx,cz,rx,rz){for(var i=-rx;i<=rx;i++)for(var k=-rz;k<=rz;k++){var d=(i*i)/(rx*rx)+(k*k)/(rz*rz);
  if(d<=1){vl.add(cx+i,0,cz+k,d>.78?0x2368a8:0x3b94d4);if(d>.8&&R()<.35)vl.add(cx+i,1,cz+k,0x8a8a8a);}}}
function cloudVL(w){var vl=new V.VL(),n=3+((R()*3)|0);for(var i=0;i<n;i++){var cw=w*(.4+R()*.4),cx=i*w*.3;box(vl,Math.round(cx),0,Math.round(R()*3),Math.round(cw),1+((R()*2)|0),3+((R()*3)|0),pick([0xd8d8d8,0xeeeeee,0xbdbdbd]));}return vl;}
function cloud(u,s,y,w){var p=wp(u,s),dx=(R()*2-1)*4;addAnim(cloudVL(w),p[0],y,p[1],function(t,a){a.m.position.x=a.bx+Math.sin(t*.25+a.bz)*dx;});}
function castle(vl,x,z){
  box(vl,x,0,z,20,6,14,YEL);box(vl,x,3,z,20,1,14,RED);
  for(var i=2;i<19;i+=4){vl.add(x+i,4,z+14,BLU);vl.add(x+i,1,z+14,BLU);}
  box(vl,x+4,6,z+3,12,5,8,YEL);box(vl,x+4,8,z+3,12,1,8,RED);
  for(var k=0;k<5;k++)box(vl,x+3+k,11+k,z+2+k,14-2*k,1,10-2*k,RED);
  box(vl,x+9,16,z+7,1,3,1,0x8a8a8a);box(vl,x+10,18,z+7,3,2,1,BLU);
  [[-2,-2],[19,-2],[-2,13],[19,13]].forEach(function(o){box(vl,x+o[0],0,z+o[1],3,9,3,YEL);box(vl,x+o[0],5,z+o[1],3,1,3,RED);box(vl,x+o[0]-1,9,z+o[1]-1,5,1,5,GRN);box(vl,x+o[0],10,z+o[1],3,1,3,GRN);vl.add(x+o[0]+1,11,z+o[1]+1,GRN);});
  box(vl,x+8,0,z+15,4,1,3,0x8a8a8a);box(vl,x+8,1,z+14,4,1,2,0x777777);
}
function gift(vl,x,z,c){box(vl,x,0,z,4,3,4,c);box(vl,x+1,0,z,2,3,4,WHT);box(vl,x,0,z+1,4,3,2,WHT);box(vl,x+1,3,z+1,2,1,2,YEL);}
function stage(vl,x,z,w,d,c){box(vl,x,0,z,w,1,d,c);}

var UNI={w:WHT,g:0xa8a8a8,y:YEL,r:RED,b:BLU,G:GRN,Y:0xf0a01d,k:0x222222};
var UNIROWS=['..........y..','.........wy..','........wwww.','.......rwwwww','......bwwwwk.','....GGwwww...','wwwwwwwww....','wwwwwwwwww...','wwwwwwwwwY...','gwwwwwwww....','.w.w..w.w....','.w.w..w.w....','.g.g..g.g....'];
var STEG={Y:YEL,r:RED,k:0x222222,o:0xf0a01d};
var STEGROWS=['.....r.r.r.r..........','....rrrrrrrrr.........','...YYYYYYYYYYY....YY..','..YYYYYYYYYYYYY..YYYY.','.YYYYYYYYYYYYYYYYYYYYk','YYYYYYYYYYYYYYYYYYYYY.','YYYYYYYYYYYYYYYYYYYY..','.oo..oo....oo..oo.....','.oo..oo....oo..oo.....'];
var REX={r:RED,k:0x222222,w:WHT};
var REXROWS=['.......rrrr..','......rrrrrrr','......rrrkrrr','......rrrrrrr','.....rrrrr...','r...rrrrrrr..','rr.rrrrrrrrr.','rrrrrrrrrrr..','.rrrrrrrrr...','..rrrrrrrr...','...rr..rr....','...rr..rr....'];
var CROC={g:GRN,k:0x222222,l:0x56c04a};
var CROCROWS=['..gg.........','.gggggggggggg','gggggggggggg.','.g.g..g.g....'];
var MER={o:0xf0a01d,s:SKIN,t:0x1fb0a8,T:0x58d8d0,b:BLU,p:0xf06aa0};
var MERROWS=['..oo.','.oooo','.osso','.ssss','psssp','.ss..','..tt.','.ttt.','.tTtt','..ttt','..Ttt','.tttt','tT..Tt'];

function unicorn(u,s,sc,flip,rainbow){var p=wp(u,s),vl=new V.VL();sprite(vl,UNIROWS,UNI,0,0,0,{s:sc,t:Math.max(2,sc*2),flip:flip});
  addAnim(vl,p[0],0,p[1],function(t,a){a.m.position.y=Math.abs(Math.sin(t*5))*1.6;a.m.rotation.z=Math.sin(t*5)*.03;},.05);}
function rainbow(x,z,r){var cols=[RED,0xf0a01d,YEL,GRN,BLU,0x7a4ac0],vl=S;
  for(var b=0;b<cols.length;b++){var rr=r-b*2;for(var a=0;a<=180;a+=2){var th=a*Math.PI/180,xx=Math.round(Math.cos(th)*rr),yy=Math.round(Math.sin(th)*rr*.8);box(vl,x+xx,yy,z,1,1,3,cols[b]);}}}
function volcano(x,z,sc){
  var vl=S,h=Math.round(16*sc),r0=Math.round(14*sc);
  for(var y=0;y<h;y++){var rr=Math.round(r0*(1-y/(h+3)));
    for(var i=-rr;i<=rr;i++)for(var k=-rr;k<=rr;k++){var d=i*i+k*k;if(d<=rr*rr){
      if(d>(rr-1.5)*(rr-1.5)||y===h-1){var c=y>h-3?0xd8481e:(y>h*.55?0x6a6a6a:0x8a8a8a);if(R()<.2)c=0x555555;
        if(y===h-1&&d<(rr-1)*(rr-1))c=0xf06a1e;vl.add(x+i,y,z+k,c);}else if(y<h-3)vl.add(x+i,y,z+k,0x777777);}}}
  for(var q=0;q<3;q++){var lx=((R()*2-1)*r0*.4)|0,lz=r0*.35|0;for(var y2=h-3;y2>1;y2--){vl.add(x+lx,y2,z+lz+((h-y2)>>1),pick([RED,0xf06a1e,YEL]));if(y2<h-6&&R()<.5)break;}}
  var cx=x+.5,cz=z+.5;
  V.emitter(46,cx,h,cz,[RED,0xf06a1e,YEL,0xf06a1e],function(d,p,tt){var sp=5*sc;d.position.set(Math.cos(p.a)*p.r*sp*tt*1.1,tt*(1.7-tt)*20*sc*(.5+p.r*.5),Math.sin(p.a)*p.r*sp*tt*1.1);d.scale.setScalar(Math.max(.001,1.6*(1-tt)));},1);
  var smoke=V.emitter(16,cx,h+4,cz,[0x9a9a9a,0xbdbdbd,0x777777],function(d,p,tt){d.position.set(Math.cos(p.a)*tt*4+tt*tt*8,tt*26*sc,Math.sin(p.a)*tt*4);d.scale.setScalar(Math.max(.001,(1+tt*3.2)*(1-tt*tt)));},.5);
}
function cake(x,z){var vl=S;box(vl,x,0,z,14,4,14,RED);box(vl,x,3,z,14,1,14,WHT);box(vl,x+3,4,z+3,8,3,8,WHT);box(vl,x+3,6,z+3,8,1,8,0xf06aa0);box(vl,x+5,7,z+5,4,3,4,YEL);
  var fl=new V.VL();var cs=[[5,5],[8,5],[5,8],[8,8],[6,6]];
  cs.forEach(function(o,i){box(vl,x+o[0],10,z+o[1],1,2,1,[BLU,GRN,RED,BLU,GRN][i]);});
  cs.forEach(function(o){fl.add(o[0],0,o[1],YEL);fl.add(o[0],1,o[1],0xf06a1e);});
  addAnim(fl,x,12,z,function(t,a){a.m.scale.y=1+Math.sin(t*14+a.bx)*.25;},.0);}
function balloon(u,s,c,ph){var p=wp(u,s),vl=new V.VL();
  for(var i=-2;i<=2;i++)for(var j=0;j<=5;j++)for(var k=-2;k<=2;k++){if(i*i+k*k+(j-2.5)*(j-2.5)*.9<=5.8)vl.add(i,10+j,k,c);}
  vl.add(0,9,0,c);for(var y=0;y<9;y++)vl.add(0,y,0,0xbdbdbd);
  addAnim(vl,p[0],0,p[1],function(t,a){a.m.position.y=Math.sin(t*1.3+ph)*2;a.m.rotation.z=Math.sin(t*.9+ph)*.04;},.12);}
function mermaid(u,s){var p=wp(u,s),vl=new V.VL();box(vl,-3,0,-2,9,3,6,0x777777);box(vl,-1,3,-1,5,1,4,0x8a8a8a);
  sprite(vl,MERROWS,MER,0,4,0,{s:2,t:3});
  addAnim(vl,p[0],0,p[1],function(t,a){a.m.position.y=Math.sin(t*1.6)*.8;a.m.rotation.y=Math.sin(t*.8)*.15;},.06);}
function fountain(u,s){var p=wp(u,s),x=p[0],z=p[1];pond(S,x,z,12,9);box(S,x-2,1,z-2,5,2,5,0x8a8a8a);box(S,x-1,3,z-1,3,2,3,0x9a9a9a);box(S,x,5,z,1,2,1,0x9a9a9a);
  V.emitter(26,x+.5,7,z+.5,[BLU,0x8cc8f0,WHT],function(d,p2,tt){d.position.set(Math.cos(p2.a)*tt*6*p2.r,tt*(1-tt)*14+0,Math.sin(p2.a)*tt*6*p2.r);d.scale.setScalar(Math.max(.001,1.1*(1-tt*.6)));},1.2);}
function train(u,s,n){var p=wp(u,s),x=p[0],z=p[1];for(var i=0;i<60;i+=2){box(S,x+i,0,z-2,1,1,1,0x6a6a6a);box(S,x+i,0,z+4,1,1,1,0x6a6a6a);}box(S,x,0,z-1,60,1,1,0x4a4a4a);box(S,x,0,z+3,60,1,1,0x4a4a4a);
  for(var c=0;c<n;c++){var cx=x+4+c*11;box(S,cx,1,z-1,9,5,5,c===0?RED:BLU);box(S,cx+1,4,z,3,2,1,0x8cc8f0);box(S,cx+5,4,z,3,2,1,0x8cc8f0);box(S,cx,1,z-1,9,1,5,0x2a2a2a);}}
function garden(u0,u1,s0,s1,dens){
  for(var s=s0;s<s1;s+=2)for(var u=u0;u<u1;u+=2){var r=R();if(r<dens*.5){var p=wp(u+R()*2,s+R()*2);if(R()<.4)flower(S,p[0],p[1]);else grass(S,p[0],p[1]);}
    else if(r<dens*.62){var q=wp(u+R()*2,s+R()*2);tree(S,q[0],q[1]);}}}
function crowd(u0,u1,s0,s1,n){for(var i=0;i<n;i++){var p=wp(u0+R()*(u1-u0),s0+R()*(s1-s0));person(S,p[0],p[1],pick(PAL),R()<.4);}}
function stegosaurus(u,s,sc,flip){var p=wp(u,s),vl=new V.VL();sprite(vl,STEGROWS,STEG,0,0,0,{s:sc,t:sc*2,flip:flip});
  addAnim(vl,p[0],0,p[1],function(t,a){a.m.rotation.z=Math.sin(t*2)*.012;a.m.position.y=Math.abs(Math.sin(t*2))*.5;},.06);}
function rex(u,s,sc,flip){var p=wp(u,s),vl=new V.VL();sprite(vl,REXROWS,REX,0,0,0,{s:sc,t:sc*2,flip:flip});
  addAnim(vl,p[0],0,p[1],function(t,a){a.m.position.y=Math.abs(Math.sin(t*3.2+a.bx))*.8;},.06);}
function croc(u,s,flip){var p=wp(u,s);sprite(S,CROCROWS,CROC,p[0],0,p[1],{s:1,t:2,flip:flip});}
function river(s,u0,u1){for(var u=u0;u<u1;u++){var yy=s+Math.sin(u*.18)*5;for(var w=-1;w<=1;w++)if(R()<.55){var p=wp(u,yy+w*2);S.add(p[0],0,p[1],pick([BLU,0x2368a8,0x8cc8f0]));}}}
function bridge(u,s){var p=wp(u,s),x=p[0],z=p[1];for(var i=0;i<6;i++)box(S,x+i,i<3?i:5-i,z,1,1,4,0x8a8a8a);}

/* ---------- build the world ---------- */
var P_START=560,STEP=11;
var PARAS=[
'Selamat ulang tahun yang ke-17, ya. Rasanya aneh sekaligus seru melihat kamu akhirnya sampai di angka ini - usia yang katanya penuh warna, banyak cerita baru, dan sering bikin orang merasa sudah "dewasa", padahal di dalam hati mungkin masih ada bagian kecil dari diri kamu yang suka hal-hal sederhana dan bikin senyum sendiri.',
'Aku nggak mau kasih ucapan yang itu-itu saja seperti "semoga panjang umur, sehat selalu, makin pintar" - meski tentu saja semua hal baik itu tetap aku doakan diam-diam buat kamu. Di usia yang ke-17 ini, aku cuma berharap kamu punya lebih banyak alasan untuk tertawa lepas tanpa perlu pura-pura kuat, lebih banyak hari di mana kamu merasa cukup dengan dirimu sendiri, dan keberanian untuk melangkah ke hal-hal yang bikin kamu penasaran.',
'Kadang hidup memang suka tiba-tiba ramai atau bikin kepala penuh, dan kalau suatu hari kamu merasa lelah, semoga kamu ingat bahwa kamu nggak harus selalu menanggung semuanya sendirian. Ada ruang kecil di balik hari-harimu yang selalu mendoakan yang terbaik untukmu - bahkan lewat hal-hal sesederhana mengingat tanggal lahirmu dan berharap senyum kamu hari ini bertahan lebih lama dari biasanya.',
'Terima kasih sudah tumbuh sejauh ini dengan caramu sendiri yang unik, hangat, dan sering kali nggak terduga. Selamat memasuki fase baru, selamat merayakan tujuh belas tahun yang berkesan, dan semoga apa pun yang kamu harapkan pelan-pelan menemukan jalannya mendekat ke kamu.'];
function wrap(t,max){var out=[],cur='';t.toUpperCase().split(/\s+/).forEach(function(w){
  while(w.length>max){var cut=w.lastIndexOf('-',max-1);cut=cut>2?cut+1:max;if(cur){out.push(cur);cur='';}out.push(w.slice(0,cut));w=w.slice(cut);}
  if(!cur)cur=w;else if((cur+' '+w).length<=max)cur+=' '+w;else{out.push(cur);cur=w;}});if(cur)out.push(cur);return out;}
function textLine(str,s,sc,color,speck){var c=W(0,s),w=72;drawText(S,str,Math.round(c[0]-w/2),Math.round(c[1]-3),sc,color,{speck:speck||.06});}

var gaps=[],s=P_START;
(function layout(){
  gaps.push(s-40);s+=40;
  PARAS.forEach(function(p,i){
    wrap(p,12).forEach(function(l){textLine(l,s,1,TXT,.07);s+=STEP;});
    s+=(i<PARAS.length-1)?(40):0;gaps.push(s-(i<PARAS.length-1?20:0));s+=(i<PARAS.length-1)?40:0;
  });
})();
var S_END=s+120;

/* wall sign "01 PESAN" */
(function(){var c=W(0,430),x=Math.round(c[0])-25,z=Math.round(c[1]);box(S,x,0,z,52,6,2,GRAY);box(S,x,0,z,2,9,2,YEL);box(S,x+50,0,z,2,9,2,GRN);wallText(S,'01 PESAN',x+5,5,z+2,1,WHT);
  box(S,x,6,z,52,1,2,0x6a6a6a);}());
/* big title lines */
(function(){var L=['ULANG','TAHUN','KE-17'];L.forEach(function(l,i){var c=W(0,485+i*21),w=V.strW(l,2)-2;drawText(S,l,Math.round(c[0]-w/2),Math.round(c[1]-7),2,0xc8c8c8,{speck:.12});});})();

/* start area: unicorn, fireworks, party garden */
unicorn(10,-40,1,false);unicorn(-18,-70,1,true);
var fwc=[[RED,YEL,WHT],[BLU,WHT,GRN],[YEL,RED,0xf06aa0],[WHT,BLU,YEL]];
[[-14,-62],[18,-52],[0,-92],[-24,-100],[26,-96]].forEach(function(o,i){var p=wp(o[0],o[1]);V.fireworks(p[0],20+i*3,p[1],8+i%2*3,fwc[i%4],60);});
cloud(24,-20,2,14);cloud(-26,20,2,10);cloud(30,150,2,12);cloud(-30,330,2,12);
garden(-34,34,60,215,.55);
(function(){var p=wp(14,112);castle(S,p[0],p[1]);var q=wp(-26,75);cake(q[0],q[1]);[[-4,70,RED],[-8,84,BLU],[3,82,YEL]].forEach(function(g){var r=wp(g[0],g[1]);gift(S,r[0],r[1],g[2]);});})();
crowd(-30,30,95,200,26);river(168,-40,40);bridge(0,162);bridge(-22,166);
fountain(-14,255);garden(-34,34,215,300,.35);crowd(8,34,225,290,8);
[[-26,-4,RED],[22,18,BLU],[30,-2,YEL],[-30,40,GRN],[26,90,0xf06aa0],[-28,130,RED],[30,210,BLU],[-30,270,YEL]].forEach(function(b,i){balloon(b[0],b[1],b[2],i);});
train(-34,345,4);cloud(0,300,3,16);
garden(-34,34,300,410,.22);
/* gaps: dinosaurs, unicorn, mermaid, volcano, finale */
(function(){
  var g=gaps;
  stegosaurus(-6,g[0]-8,2,false);rex(24,g[0]+14,1,true);croc(-30,g[0]+10,false);cactus(S,wp(32,g[0]-20)[0],wp(32,g[0]-20)[1],10);cactus(S,wp(-32,g[0]+25)[0],wp(-32,g[0]+25)[1],8);
  var pr=wp(0,g[1]);rainbow(pr[0]-18,pr[1],20);unicorn(4,g[1]+4,2,false);cloud(-20,g[1]-16,2,12);
  var pm=wp(0,g[2]);pond(S,pm[0],pm[1],16,11);mermaid(-2,g[2]);croc(24,g[2]+16,true);
  var pv=wp(-2,g[3]);volcano(pv[0],pv[1],1.6);cactus(S,wp(26,g[3]+14)[0],wp(26,g[3]+14)[1],9);
  /* edge scenery along the text */
  for(var q=P_START+40;q<S_END-100;q+=48){var side=((q/48)|0)%2?1:-1,e=wp(side*(40+R()*6),q);
    var k=R();if(k<.34)cactus(S,e[0],e[1],7+((R()*5)|0));else if(k<.64)tree(S,e[0],e[1]);else if(k<.82)croc(side*38,q,side>0);else {var pp=wp(side*40,q);pond(S,pp[0],pp[1],7,5);}
    if(R()<.5)cloud(side*(42+R()*4),q+20,2,8);}
  /* finale */
  var fe=S_END-40,c=W(0,fe),cx=Math.round(c[0]),cz=Math.round(c[1]);
  var cols=[YEL,RED],digs=['1','7'];
  digs.forEach(function(d,i){var gg=FONT[d];for(var r=0;r<7;r++)for(var cc=0;cc<5;cc++)if(gg[r]&(16>>cc))box(S,cx-14+i*17+cc*3,0,cz-10+r*3,3,3,3,[YEL,RED,GRN,BLU][(r+cc+i)%4]);});
  var kk=wp(-18,fe+34);cake(kk[0],kk[1]);var k2=wp(22,fe+30);gift(S,k2[0],k2[1],BLU);var k3=wp(28,fe+20);gift(S,k3[0],k3[1],RED);
  [[-26,fe-20,RED],[24,fe-26,YEL],[-6,fe-34,BLU],[30,fe+4,GRN],[-30,fe+10,YEL]].forEach(function(b,i){balloon(b[0],b[1],b[2],i+3);});
  [[-12,fe-70],[16,fe-62],[-2,fe-98],[26,fe-96],[-28,fe-92]].forEach(function(o,i){var p=wp(o[0],o[1]);V.fireworks(p[0],20+i*4,p[1],10+i%2*3,fwc[i%4],70);});
  crowd(-30,30,fe+24,fe+60,12);
})();
/* confetti cubes everywhere */
(function(){for(var i=0;i<1700;i++){var p=wp((R()*2-1)*50,-140+R()*(S_END+160)),y=R()<.2?(1+((R()*3)|0)):0;S.add(p[0],y,p[1],pick(PAL));}
  for(var j=0;j<44;j++){var q=wp((R()*2-1)*30,-40+R()*130);S.add(q[0],0,q[1],pick(PAL));}})();

var mesh=V.toMesh(S,.12);V.scene.add(mesh);
V.world={sStart:14,sEnd:S_END,n:S.p.length/4};
})();
(function(){
'use strict';
var V=window.__V,THREE=V.THREE,renderer=V.renderer,camera=V.camera,scene=V.scene,anims=V.anims,ST=V.ST,CT=V.CT;
var root=document.documentElement,spacer=document.getElementById('spacer'),intro=document.getElementById('intro'),
    menu=document.getElementById('menu'),hint=document.getElementById('hint'),snd=document.getElementById('snd'),load=document.getElementById('load');
var reduce=window.matchMedia&&window.matchMedia('(prefers-reduced-motion: reduce)').matches;
var sStart=V.world.sStart,sEnd=V.world.sEnd;
var aspect=1,baseH=140,scrollable=1000;
function resize(){
  var w=window.innerWidth,h=window.innerHeight;aspect=w/h;
  renderer.setSize(w,h,false);
  baseH=aspect<1?62/aspect:84;
  scrollable=(sEnd-sStart)*(h*Math.sin(36*Math.PI/180)/baseH)*.85;
  spacer.style.height=(h+scrollable)+'px';
}
window.addEventListener('resize',resize);resize();
root.classList.add('locked');

var started=false,tStart=0,ps=0,lastScrollY=0;
function ease(x){return x<.5?4*x*x*x:1-Math.pow(-2*x+2,3)/2;}
function lerp(a,b,t){return a+(b-a)*t;}
var T0=new THREE.Vector3(0,0,10),T=new THREE.Vector3(),camS=0;
function frame(now){
  var t=now/1000,tt=0;
  if(started){tt=Math.min(1,(now-tStart)/(reduce?1:2800));}
  var e=ease(tt);
  var sy=window.scrollY||0,p=started?Math.max(0,Math.min(1,sy/scrollable)):0;
  ps+=(p-ps)*(reduce?1:.09);
  var s=sStart+ps*(sEnd-sStart);camS=s;
  var pathX=ST*s,pathZ=CT*s;
  T.set(lerp(T0.x,pathX,e),0,lerp(T0.z,pathZ,e));
  var el=lerp(89.3,36,e)*Math.PI/180,az=lerp(0,-35,e)*Math.PI/180,D=300;
  camera.position.set(T.x+Math.sin(az)*Math.cos(el)*D,T.y+Math.sin(el)*D,T.z+Math.cos(az)*Math.cos(el)*D);
  camera.lookAt(T);
  var zoom=reduce?1:1-.42*Math.sin(Math.PI*Math.pow(tt,.7));
  var hh=baseH*zoom/2;camera.left=-hh*aspect;camera.right=hh*aspect;camera.top=hh;camera.bottom=-hh;camera.updateProjectionMatrix();
  if(!reduce){for(var i=0;i<anims.length;i++){var a=anims[i];if(Math.abs(a.s-camS)<320)a.fn(t,a);}}
  renderer.render(scene,camera);
  if(started&&tt>=1&&sy<24)hint.classList.add('on');
  if(sy>60)hint.classList.remove('on');
  requestAnimationFrame(frame);
}
requestAnimationFrame(function(n){frame(n);load.classList.add('gone');});

/* ---------- start (tap) ---------- */
function start(){
  if(started)return;started=true;tStart=performance.now();
  root.classList.remove('locked');window.scrollTo(0,0);
  intro.classList.add('gone');menu.classList.add('on');startAudio();
}
intro.addEventListener('click',start);

/* ---------- music: Selamat Ulang Tahun (chiptune) ---------- */
var AC=null,master=null,muted=false;
var M=[[392,.5],[392,.5],[440,1],[392,1],[523,1],[494,2],[392,.5],[392,.5],[440,1],[392,1],[587,1],[523,2],[392,.5],[392,.5],[784,1],[659,1],[523,1],[494,1],[440,1],[698,.5],[698,.5],[659,1],[523,1],[587,1],[523,2]];
function note(f,t,d,type,g){var o=AC.createOscillator(),v=AC.createGain();o.type=type;o.frequency.value=f;
  v.gain.setValueAtTime(0,t);v.gain.linearRampToValueAtTime(g,t+.02);v.gain.exponentialRampToValueAtTime(.0001,t+d);o.connect(v);v.connect(master);o.start(t);o.stop(t+d+.05);}
function loop(t0){
  var t=t0,beat=.38;
  M.forEach(function(n,i){note(n[0],t,n[1]*beat*.95,'square',.5);if(n[1]>=1)note(n[0]/2,t,n[1]*beat*.95,'triangle',.5);t+=n[1]*beat;});
  var next=t+1.4;setTimeout(function(){if(AC)loop(next);},Math.max(200,(next-AC.currentTime-.6)*1000));
}
function startAudio(){try{var C=window.AudioContext||window.webkitAudioContext;if(!C)return;AC=new C();master=AC.createGain();master.gain.value=muted?0:.1;master.connect(AC.destination);if(AC.state==='suspended')AC.resume();loop(AC.currentTime+.15);}catch(err){AC=null;}}
snd.addEventListener('click',function(){muted=!muted;snd.classList.toggle('off',muted);if(master)master.gain.value=muted?0:.1;});
document.addEventListener('visibilitychange',function(){if(!AC)return;if(document.hidden)AC.suspend();else AC.resume();});
})();
</script>
