# strike-Force
STRIKE FORCE – realistyczna gra FPS 3D inspirowana Counter-Strike 2.
<!DOCTYPE html>
<html lang="pl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>STRIKE FORCE</title>
<style>
html,body{margin:0;width:100%;height:100%;overflow:hidden;background:#101820;font-family:Arial;color:white}
canvas{display:block}
#menu{position:absolute;inset:0;background:linear-gradient(90deg,#080d12ed,#080d1260),url('https://images.unsplash.com/photo-1519608487953-e999c86e7455?w=1600') center/cover;display:flex;flex-direction:column;justify-content:center;padding:8%;z-index:5}
h1{font-size:clamp(48px,8vw,100px);margin:0;color:#e5e9ed;letter-spacing:5px}
button{background:#c59b42;border:0;padding:17px 35px;font-size:20px;font-weight:bold;cursor:pointer;margin-top:25px;width:230px}
#hud{display:none;position:absolute;inset:0;pointer-events:none}
#cross{position:absolute;left:50%;top:50%;font-size:25px;transform:translate(-50%,-50%)}
#info{position:absolute;bottom:20px;left:20px;background:#101820cc;padding:15px}
#help{position:absolute;top:15px;left:15px;background:#101820cc;padding:12px}
#health{color:#8fdb8f}
</style>
</head>
<body>
<div id="menu">
<h1>STRIKE FORCE</h1>
<p>TRAINING GROUND</p>
<p>Tryb treningowy • Baza wojskowa</p>
<button onclick="startGame()">ROZPOCZNIJ GRĘ</button>
</div>
<div id="hud">
<div id="help">WASD – ruch | Mysz – rozglądanie | ESC – pauza</div>
<div id="cross">+</div>
<div id="info"><span id="health">ZDROWIE: 100</span><br>BOTY: <span id="bots">5</span></div>
</div>
<script src="https://cdn.babylonjs.com/babylon.js"></script>
<script>
let engine,scene,camera,keys={},started=false,bots=[];
function startGame(){
if(!window.BABYLON){alert("Nie udało się załadować silnika 3D. Sprawdź połączenie z internetem.");return;}
document.getElementById("menu").style.display="none";
document.getElementById("hud").style.display="block";
if(!engine) createWorld();
started=true;
canvas.requestPointerLock();
}
const canvas=document.createElement("canvas");
document.body.appendChild(canvas);
function createWorld(){
engine=new BABYLON.Engine(canvas,true);
scene=new BABYLON.Scene(engine);
scene.clearColor=new BABYLON.Color4(.42,.52,.57,1);
camera=new BABYLON.UniversalCamera("camera",new BABYLON.Vector3(0,2,-12),scene);
camera.attachControl(canvas,true);
camera.speed=.35;
camera.angularSensibility=3500;
camera.keysUp=[87];camera.keysDown=[83];camera.keysLeft=[65];camera.keysRight=[68];
camera.minZ=.1;
scene.activeCamera=camera;
let light=new BABYLON.HemisphericLight("light",new BABYLON.Vector3(0,1,0),scene);
light.intensity=.9;
let ground=BABYLON.MeshBuilder.CreateGround("ground",{width:100,height:100},scene);
let mat=new BABYLON.StandardMaterial("groundmat",scene);
mat.diffuseColor=new BABYLON.Color3(.25,.29,.25);
ground.material=mat;
function building(x,z,w,h,d,color){
let b=BABYLON.MeshBuilder.CreateBox("building",{width:w,height:h,depth:d},scene);
b.position.set(x,h/2,z);
let m=new BABYLON.StandardMaterial("mat"+x+z,scene);
m.diffuseColor=color;b.material=m;
}
for(let i=-2;i<=2;i++){
building(i*13,18,8,5,8,new BABYLON.Color3(.35,.38,.4));
building(i*13,-25,8,5,8,new BABYLON.Color3(.32,.35,.37));
}
for(let i=0;i<5;i++){
let bot=BABYLON.MeshBuilder.CreateBox("bot",{width:1,height:2,depth:1},scene);
bot.position.set(Math.random()*24-12,1,Math.random()*25+5);
let bm=new BABYLON.StandardMaterial("botmat"+i,scene);
bm.diffuseColor=new BABYLON.Color3(.55,.18,.12);
bot.material=bm;bots.push(bot);
}
document.getElementById("bots").textContent=bots.length;
engine.runRenderLoop(()=>{
if(started){
let t=Date.now()/1000;
bots.forEach((b,i)=>{b.position.x+=Math.sin(t+i)*.008;b.position.z+=Math.cos(t+i)*.008;});
}
scene.render();
});
window.addEventListener("resize",()=>engine.resize());
}
window.addEventListener("keydown",e=>{keys[e.key.toLowerCase()]=true;if(e.key==="Escape")started=false;});
window.addEventListener("keyup",e=>keys[e.key.toLowerCase()]=false);
</script>
</body>
</html>
