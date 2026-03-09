<!DOCTYPE html>
<html>
<head>
<title>Lab Incident</title>

<style>
body{
margin:0;
background:black;
overflow:hidden;
}

canvas{
display:block;
margin:auto;
background:#101010;
}
</style>

</head>

<body>

<canvas id="game" width="960" height="500"></canvas>

<script>

const canvas=document.getElementById("game");
const ctx=canvas.getContext("2d");

const gravity=0.6;

let keys={};

document.addEventListener("keydown",e=>keys[e.key]=true);
document.addEventListener("keyup",e=>keys[e.key]=false);

let player={
x:120,
y:200,
w:40,
h:60,
vx:0,
vy:0,
speed:5,
jump:12,
grounded:false,
health:100,
weapon:"pistol"
};

let bullets=[];

let platforms=[
{x:0,y:440,w:960,h:60},
{x:200,y:350,w:200,h:20},
{x:450,y:300,w:200,h:20},
{x:750,y:250,w:150,h:20}
];

let enemies=[
{x:700,y:400,w:40,h:40,type:"zombie",speed:1,health:2},
{x:500,y:270,w:30,h:30,type:"crawler",speed:2,health:1},
{x:880,y:400,w:40,h:40,type:"alien",speed:1.5,health:3}
];

let exitDoor={x:920,y:380,w:40,h:60};

document.addEventListener("keydown",e=>{

if(e.key==="1") player.weapon="pistol";
if(e.key==="2") player.weapon="shotgun";

});

document.addEventListener("click",shoot);

function shoot(){

if(player.weapon==="pistol"){

bullets.push({
x:player.x+player.w,
y:player.y+30,
speed:10,
damage:1
});

}

if(player.weapon==="shotgun"){

for(let i=0;i<5;i++){

bullets.push({
x:player.x+player.w,
y:player.y+30+(Math.random()*10-5),
speed:9,
damage:1
});

}

}

}

function update(){

player.vx=0;

if(keys["a"]) player.vx=-player.speed;
if(keys["d"]) player.vx=player.speed;

if(keys["w"] && player.grounded){

player.vy=-player.jump;
player.grounded=false;

}

player.x+=player.vx;

player.vy+=gravity;
player.y+=player.vy;

player.grounded=false;

for(let p of platforms){

if(
player.x<p.x+p.w &&
player.x+player.w>p.x &&
player.y<p.y+p.h &&
player.y+player.h>p.y
){

if(player.vy>0){

player.y=p.y-player.h;
player.vy=0;
player.grounded=true;

}

}

}

for(let b of bullets){
b.x+=b.speed;
}

for(let e of enemies){

if(e.x>player.x) e.x-=e.speed;
if(e.x<player.x) e.x+=e.speed;

if(
player.x<e.x+e.w &&
player.x+player.w>e.x &&
player.y<e.y+e.h &&
player.y+player.h>e.y
){

player.health-=0.2;

}

}

for(let i=enemies.length-1;i>=0;i--){

let e=enemies[i];

for(let j=bullets.length-1;j>=0;j--){

let b=bullets[j];

if(
b.x<e.x+e.w &&
b.x+10>e.x &&
b.y<e.y+e.h &&
b.y+4>e.y
){

e.health-=b.damage;
bullets.splice(j,1);

if(e.health<=0) enemies.splice(i,1);

break;

}

}

}

if(
player.x<exitDoor.x+exitDoor.w &&
player.x+player.w>exitDoor.x &&
player.y<exitDoor.y+exitDoor.h &&
player.y+player.h>exitDoor.y
){

alert("You escaped the lab!");
location.reload();

}

}

function draw(){

ctx.clearRect(0,0,canvas.width,canvas.height);

ctx.fillStyle="#1b1b1b";
ctx.fillRect(0,0,960,500);

ctx.fillStyle="#444";

for(let p of platforms){
ctx.fillRect(p.x,p.y,p.w,p.h);
}

ctx.fillStyle="white";
ctx.fillRect(player.x,player.y,player.w,player.h);

ctx.fillStyle="yellow";

for(let b of bullets){
ctx.fillRect(b.x,b.y,10,4);
}

for(let e of enemies){

if(e.type==="zombie") ctx.fillStyle="green";
if(e.type==="crawler") ctx.fillStyle="orange";
if(e.type==="alien") ctx.fillStyle="purple";

ctx.fillRect(e.x,e.y,e.w,e.h);

}

ctx.fillStyle="cyan";
ctx.fillRect(exitDoor.x,exitDoor.y,exitDoor.w,exitDoor.h);

ctx.fillStyle="white";
ctx.font="18px Arial";
ctx.fillText("Health: "+Math.floor(player.health),20,30);
ctx.fillText("Weapon: "+player.weapon,20,55);

}

function loop(){

update();
draw();
requestAnimationFrame(loop);

}

loop();

</script>

</body>
</html>
