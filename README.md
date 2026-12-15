cd /mnt/user-data/outputs && cat > /tmp/p6.py <<'PYEOF'
s=open('openworld.html',encoding='utf-8').read()
def rep(x,y,n=1):
    global s
    assert s.count(x)==n,(s.count(x),x[:100])
    s=s.replace(x,y)
rep("ae:[],wp:[],w:-1}","ae:[],wp:[],w:-1,lic:{}}")
rep('<button class="pill" id="jobbtn" style="display:none"></button>','<button class="pill" id="jobbtn" style="display:none"></button><button class="pill" id="talkbtn" style="display:none"></button>')
rep("n.m=makeCar(T,NCOL[i%NCOL.length]);scene.add(n.m);npcs.push(n)}","n.k=T;n.m=makeCar(T,NCOL[i%NCOL.length]);scene.add(n.m);npcs.push(n)}")
# плавная камера
rep("const joy={x:0,y:0};let camYaw=0,","const joy={x:0,y:0};let cyS=0,coS=0,camYaw=0,")
rep("const ga=F==foot?camYaw:F.a+camOff,","cyS+=(camYaw-cyS)*Math.min(1,dt*7);coS+=(camOff-coS)*Math.min(1,dt*7);const ga=F==foot?cyS:F.a+coS,")
i=s.index("const ux=");j=s.index(";let da=",i);s=s[:i]+s[i:j].replace("camYaw","cyS")+s[j:]
rep("if(state=='foot')camYaw-=(e.clientX-drag.x)*.008;else camOff-=(e.clientX-drag.x)*.008;camPh=clamp(camPh-(e.clientY-drag.y)*.02,-1.5,6);","const ddx=clamp(e.clientX-drag.x,-30,30),ddy=clamp(e.clientY-drag.y,-30,30);if(state=='foot')camYaw-=ddx*.0035;else camOff-=ddx*.0035;camPh=clamp(camPh-ddy*.012,-1.5,6);")
rep("camYaw=car.a}","camYaw=cyS=car.a}")
# угон
rep("function nearVeh(){let b=null,bd=5;for(const v of vehs){const d=Math.hypot(v.m.position.x-foot.x,v.m.position.z-foot.z);if(d<bd){bd=d;b=v}}return b}",
"function nearVeh(){let b=null,bd=5;for(const v of vehs){const d=Math.hypot(v.m.position.x-foot.x,v.m.position.z-foot.z);if(d<bd){bd=d;b=v}}for(const n of npcs){const d=Math.hypot(n.x-foot.x,n.z-foot.z);if(d<4.5&&d<bd){bd=d;b={m:n.m,k:n.k||'std',npc:n}}}return b}")
rep("const P=VP[v.k]||VP.std;player=v.m;","const P=VP[v.k]||VP.std;if(v.npc){npcs.splice(npcs.indexOf(v.npc),1);vehs.push({m:v.m,k:v.k});crime(v.k=='pol'?2:1);toast('Угон!')}player=v.m;")
rep("t2=pl?'Выйти ⏏':'Сесть 🚗';","t2=pl?'Выйти ⏏':(nv&&nv.npc?'Угнать 🚗':'Сесть 🚗');")
# работы по лицензии
rep("t=job?'✖ Отменить: '+JB[job.k].n:can?'💼 '+JB[car.k].n+' (+'+JB[car.k].r+' 💰)':'';","t=job?'✖ Отменить: '+JB[job.k].n:can?(set.lic[car.k]?'💼 '+JB[car.k].n+' (+'+JB[car.k].r+' 💰)':'🔒 '+JB[car.k].n+': сначала собеседование 💬'):'';")
rep("else if(inCar&&state=='play'&&JB[car.k])startJob(car.k)}","else if(inCar&&state=='play'&&JB[car.k]){if(set.lic[car.k])startJob(car.k);else toast('Сначала пройди собеседование 💬 у вербовщика в здании')}}")
# звёзды в HUD
rep("$('ds').textContent='💰 '+set.coins}","$('ds').textContent='💰 '+set.coins+(wanted?'  '+'★'.repeat(wanted)+'☆'.repeat(6-wanted):'')}")
# люди: смерть, твёрдость
rep("_p.set(n.x,.06+Math.abs(Math.cos(n.ph))*.04,n.z)","_p.set(n.x,n.dead?-100:.06+Math.abs(Math.cos(n.ph))*.04,n.z)")
rep("collect(car.x,car.z)\n}","for(const n of peds)if(!n.dead){const dx=car.x-n.x,dz=car.z-n.z,d=Math.hypot(dx,dz);if(d<car.r+.4){if(Math.abs(car.v)>3){killPed(n,1);car.v*=.92}else if(d>0){car.x+=dx/d*(car.r+.4-d);car.z+=dz/d*(car.r+.4-d)}}}\n collect(car.x,car.z)\n}")
rep("collect(foot.x,foot.z);foot.ph+=","for(const n of peds)if(!n.dead){const dx=foot.x-n.x,dz=foot.z-n.z,d=Math.hypot(dx,dz);if(d<.8&&d>0){foot.x+=dx/d*(.8-d);foot.z+=dz/d*(.8-d)}}\n for(const n of npcs){const dx=foot.x-n.x,dz=foot.z-n.z,d=Math.hypot(dx,dz);if(d<1.8&&d>0){foot.x+=dx/d*(1.8-d);foot.z+=dz/d*(1.8-d)}}\n collect(foot.x,foot.z);foot.ph+=")
rep("if(b.w&&job&&job.k=='fire'","if(!b.w){for(const n of peds)if(!n.dead&&Math.abs(b.x-n.x)<.6&&Math.abs(b.z-n.z)<.6&&b.y<1.9){killPed(n,1);hit=1}for(const c of cops.slice())if(Math.abs(b.x-c.x)<1.6&&Math.abs(b.z-c.z)<2.4){c.hp-=b.rk?10:1;hit=1;if(c.hp<=0)killCop(c)}}if(b.w&&job&&job.k=='fire'")
rep("if(!b.w)boom(b.x,b.y,b.z,b.rk?7:1.2,b.rk?0xff7a22:0xfff1a8);","if(!b.w)boom(b.x,b.y,b.z,b.rk?7:1.2,b.rk?0xff7a22:0xfff1a8);if(b.rk)for(const n of peds)if(!n.dead&&Math.hypot(n.x-b.x,n.z-b.z)<6)killPed(n,1);")
rep("shootCar();stepJob(dt);","shootCar();stepJob(dt);stepCops(dt);stepBody(dt);")
rep("jobUI();const vis=","jobUI();talkUI();const vis=")
big=r'''// розыск, полиция, вертолёты, кровь
let wanted=0,heat=0,bust=0;const cops=[],helis=[],corpses=[];
function crime(n){const w=wanted;wanted=Math.min(6,wanted+n);heat=0;if(!w&&wanted)toast('★ Вас разыскивает полиция!')}
function blood(x,z){boom(x,hgt(x,z)+.8,z,1.6,0xa30b0b);const m=new THREE.Mesh(new THREE.CircleGeometry(.9,12).rotateX(-Math.PI/2),new THREE.MeshBasicMaterial({color:0x7a0a0a,transparent:true,opacity:.85,depthWrite:false}));m.position.set(x,.09,z);scene.add(m);corpses.push({m,t:0,pool:1})}
function killPed(n,w){if(n.dead)return;n.dead=1;n.rt=30;blood(n.x,n.z);const h=npcH(n.x,n.z,n.a,0xb0b8c0,0x3a4a5e);h.rotation.x=-Math.PI/2;h.position.y=.25;corpses.push({m:h,t:0});if(w)crime(1)}
function stepBody(dt){for(const n of peds)if(n.dead&&(n.rt-=dt)<=0)n.dead=0;
 for(let i=corpses.length-1;i>=0;i--){const c=corpses[i];c.t+=dt;if(c.pool)c.m.material.opacity=Math.max(0,.85-(c.t-12)*.15);if(c.t>18){scene.remove(c.m);corpses.splice(i,1)}}}
function spawnCop(P){let p,t=0;do{p=rp();t++}while(Math.hypot(p.x-P.x,p.z-P.z)<70&&t<20);const m=makeCar('pol',0);m.position.set(p.x,.06,p.z);scene.add(m);cops.push({m,x:p.x,z:p.z,a:0,v:0,hp:10,st:0,sd:1})}
function killCop(c){boom(c.x,1.2,c.z,5,0xff7a22);scene.remove(c.m);const i=cops.indexOf(c);if(i>=0)cops.splice(i,1);crime(1)}
function mkHeli(){const g=new THREE.Group(),b=new THREE.Mesh(new THREE.SphereGeometry(1.2,12,8),ph(0x1b2a49,60));b.scale.set(1,.9,1.8);g.add(b);
 const tl=new THREE.Mesh(new THREE.CylinderGeometry(.18,.1,4,8).rotateX(Math.PI/2),ph(0x1b2a49,40));tl.position.z=3.2;g.add(tl);
 const rt=new THREE.Group();rt.position.y=1.3;for(let i=0;i<2;i++){const r=new THREE.Mesh(new THREE.BoxGeometry(7,.05,.3),blk);r.rotation.y=i*Math.PI/2;rt.add(r)}g.add(rt);g.userData.rt=rt;
 const lt=new THREE.Mesh(new THREE.ConeGeometry(4,24,16,1,true),new THREE.MeshBasicMaterial({color:0xfff4b0,transparent:true,opacity:.16,depthWrite:false,side:THREE.DoubleSide,fog:false}));lt.position.y=-12;g.add(lt);return g}
function arrest(){toast('🚔 Вас арестовали! −25% 💰');set.coins=Math.floor(set.coins*.75);sv();wanted=0;bust=0;heat=0;state='foot';inCar=false;car.v=0;foot.x=30;foot.z=48;foot.v=0}
function stepCops(dt){
 if(!wanted){if(cops.length||helis.length){for(const c of cops)scene.remove(c.m);cops.length=0;for(const h of helis)scene.remove(h.m);helis.length=0}return}
 if(state=='menu')return;
 const inC=inCar&&state=='play',P=inC?car:foot,hw=Math.min(4,Math.max(0,wanted-2));
 while(cops.length<Math.min(12,wanted*2))spawnCop(P);while(cops.length>wanted*2)scene.remove(cops.pop().m);
 while(helis.length<hw){const m=mkHeli();scene.add(m);const a=Math.random()*6.28;helis.push({m,x:P.x+Math.cos(a)*70,z:P.z+Math.sin(a)*70,a})}while(helis.length>hw)scene.remove(helis.pop().m);
 let near=999;
 for(const c of cops){const dx=P.x-c.x,dz=P.z-c.z,d=Math.hypot(dx,dz);near=Math.min(near,d);let da=Math.atan2(-dx,-dz)-c.a;da=Math.atan2(Math.sin(da),Math.cos(da));
  if(c.st>0){c.st-=dt;c.a+=c.sd*2*dt}else c.a+=clamp(da,-2.4*dt,2.4*dt);
  const pv_=inC?Math.abs(car.v):5,vt=d<6?(inC&&pv_>5?pv_:0):Math.min(30+wanted*2.5,12+d*.4+pv_);
  c.v+=(vt-c.v)*Math.min(1,dt*2);c.x-=Math.sin(c.a)*c.v*dt;c.z-=Math.cos(c.a)*c.v*dt;
  for(const b of bl){const cx=clamp(c.x,b.x-b.hw,b.x+b.hw),cz=clamp(c.z,b.z-b.hd,b.z+b.hd),ex=c.x-cx,ez=c.z-cz,e=Math.hypot(ex,ez);if(e<2&&e>0){c.x=cx+ex/e*2;c.z=cz+ez/e*2;c.v*=.8;if(c.st<=0){c.st=.5;c.sd=Math.random()<.5?1:-1}}}
  if(inC&&d<car.r+1.8&&d>0){car.x+=dx/d*(car.r+1.8-d);car.z+=dz/d*(car.r+1.8-d);car.v*=.8}
  c.m.position.set(c.x,.06,c.z);c.m.rotation.y=c.a;const fl=c.m.userData.fl;if(fl){const on=Math.floor(performance.now()/180)%2;fl[0].visible=!!on;fl[1].visible=!on}}
 helis.forEach((h,i)=>{h.a+=dt*(.5+i*.07);const r=14+i*6,tx=P.x+Math.cos(h.a)*r,tz=P.z+Math.sin(h.a)*r;h.x+=(tx-h.x)*Math.min(1,dt*1.2);h.z+=(tz-h.z)*Math.min(1,dt*1.2);
  h.m.position.set(h.x,hgt(h.x,h.z)+24,h.z);h.m.rotation.y=-h.a;h.m.userData.rt.rotation.y+=dt*30});
 const slow=!inC||Math.abs(car.v)<3;bust=near<6&&slow?bust+dt:Math.max(0,bust-dt*.5);if(bust>2.5){arrest();return}
 if(near<55)heat=0;else heat+=dt*(helis.length?.4:1);
 if(heat>14){heat=0;wanted--;toast(wanted?'Розыск снижен':'Вы оторвались от полиции')}}
// собеседования
const REC=[{k:'amb',x:-29,z:-11,n:'Больница: набор парамедиков'},{k:'fire',x:100,z:44,n:'Пожарная часть: набор'},{k:'taxi',x:-90,z:-13,n:'Таксопарк: набор водителей'},{k:'truck',x:146,z:126,n:'Военная база: набор водителей'}];
for(const r of REC){npcH(r.x,r.z,Math.PI,0x2f6fdb,0x1b2740);const m=new THREE.Mesh(new THREE.SphereGeometry(.25,10,8),new THREE.MeshBasicMaterial({color:0xffd000}));m.position.set(r.x,2.6,r.z);scene.add(m)}
const QZ={amb:[{q:'Человек без сознания, но дышит. Что делать?',a:['Уложить в устойчивое боковое положение и вызвать помощь','Дать воды','Посадить и похлопать по щекам']},{q:'Как едет скорая на вызов?',a:['С маячком, соблюдая безопасность','Игнорируя всех подряд','Очень медленно']},{q:'При сильном кровотечении надо…',a:['Прижать рану чистой повязкой','Промыть рану сладким чаем','Подождать']}],
fire:[{q:'Чем нельзя тушить электроприборы под напряжением?',a:['Водой','Углекислотным огнетушителем','Песком']},{q:'Что сделать первым при пожаре?',a:['Вызвать 112 и вывести людей','Открыть все окна','Искать вещи']},{q:'Куда направляют струю?',a:['На очаг огня','В небо','На людей']}],
taxi:[{q:'Пассажир сел в машину. Что обязательно?',a:['Ехать по правилам и безопасно','Ехать как можно быстрее','Не останавливаться на красный']},{q:'Куда едет такси?',a:['Туда, куда указал пассажир','Куда хочется водителю','Всегда в центр']},{q:'Как вести себя с пассажиром?',a:['Вежливо','Грубо','Не отвечать']}],
truck:[{q:'Что проверить перед выездом с грузом?',a:['Крепление груза и тормоза','Только радио','Ничего']},{q:'Как ехать с тяжёлым грузом?',a:['Плавно, с запасом дистанции','Резко тормозить','Лихо на поворотах']},{q:'Куда доставляют груз?',a:['В указанную точку','Домой водителю','Никуда']}]};
function openTest(k){const Q=QZ[k].map(q=>({q:q.q,o:q.a.map((t,i)=>({t,c:i==0})).sort(()=>Math.random()-.5)}));let i=0,ok=0;
 const show=()=>{const L=$('slist');L.innerHTML='';
  if(i>=Q.length){const pass=ok>=Q.length-1;$('stitle').textContent=pass?'Тест сдан!':'Тест не сдан';$('sbal').textContent=ok+' из '+Q.length;if(pass){set.lic[k]=1;sv();toast('Вы приняты на работу!')}
   const b=document.createElement('button');b.className='chip';b.textContent=pass?'Отлично':'Попробую позже';b.onclick=()=>{$('shop').style.display='none'};L.appendChild(b);return}
  $('stitle').textContent='Собеседование ('+(i+1)+'/'+Q.length+')';$('sbal').textContent=Q[i].q;
  Q[i].o.forEach(o=>{const b=document.createElement('button');b.className='chip';b.textContent=o.t;b.onclick=()=>{if(o.c)ok++;i++;show()};L.appendChild(b)})};
 show();$('shop').style.display='flex'}
let nearRec=null;
function talkUI(){nearRec=state=='foot'?REC.find(r=>!set.lic[r.k]&&Math.hypot(r.x-foot.x,r.z-foot.z)<3.5):null;const b=$('talkbtn'),t=nearRec?'💬 '+nearRec.n:'';b.style.display=t?'':'none';if(t&&b.textContent!==t)b.textContent=t}
$('talkbtn').onclick=()=>{if(nearRec)openTest(nearRec.k)};
'''
rep("let prev=performance.now();",big+"let prev=performance.now();")
open('openworld.html','w',encoding='utf-8').write(s)
import re
open('/tmp/c.js','w').write(re.findall(r'<script>(.*?)</script>',s,re.S)[-1])
print('ok')
PYEOF
python3 /tmp/p6.py && node --check /tmp/c.js && cd /tmp/t && python3 - <<'PY'
s=open('run.js').read()
s=s.split("try{vm.runInContext(\"$('go').onclick();state='foot'")[0]
s+='''
try{
 vm.runInContext("$('go').onclick();state='foot';inCar=false;foot.x=3;foot.z=-40;crime(6)",sb);run(300);
 console.log('wanted',vm.runInContext("[wanted,cops.length,helis.length].join()",sb));
 vm.runInContext("const p=peds[0];foot.x=p.x;foot.z=p.z;killPed(p,1)",sb);run(20);console.log('kill',vm.runInContext("[peds[0].dead,corpses.length,wanted].join()",sb));
 vm.runInContext("const n=npcs[0];foot.x=n.x;foot.z=n.z+2;wanted=0;$('act').onclick()",sb);run(5);console.log('theft',vm.runInContext("[inCar,car.k,wanted,npcs.length].join()",sb));
 vm.runInContext("$('act').onclick();openTest('amb')",sb);console.log('test ok');
 vm.runInContext("set.lic.amb=1;wanted=1",sb);run(900);console.log('chase',vm.runInContext("[wanted,cops.length,bust.toFixed(1),state].join()",sb));
}catch(e){console.log('ERR',e.stack.split('\\n').slice(0,5).join('\\n'))}
'''
open('run2.js','w').write(s)
PY
node run2.js 2>&1 | tail -10# Cars
.L.L.4
