(()=>{
'use strict';
const LIB='https://cdn.jsdelivr.net/npm/@gradio/client@1/+esm';
const SHAPE=['tencent/Hunyuan3D-2.1','tencent/Hunyuan3D-2'];
const IMAGE='black-forest-labs/FLUX.1-schnell';
let lib=null;
async function call(space,endpoint,values,token){
 lib=lib||await import(LIB);
 const app=await lib.Client.connect(space,token?{hf_token:token,token}:{});
 const info=await app.view_api();
 const ep=info.named_endpoints[endpoint];
 if(!ep)throw new Error('O servidor '+space+' mudou e precisa de atualização.');
 const args={};
 for(const p of ep.parameters)if(p.parameter_name in values)args[p.parameter_name]=values[p.parameter_name];
 return (await app.predict(endpoint,args)).data;
}
function find(x,re){
 if(!x||typeof x!=='object')return null;
 if(typeof x.url==='string'&&re.test(x.url))return x.url;
 for(const v of Object.values(x)){const r=find(v,re);if(r)return r}
 return null;
}
const quota=e=>/quota/i.test(e&&e.message||'');
function explain(e){
 if(quota(e))return new Error('A cota grátis de hoje acabou. Ela volta em 24 horas. Uma chave grátis do Hugging Face aumenta a cota.');
 return new Error('O servidor não respondeu ('+((e&&e.message)||'sem detalhes')+'). Tente de novo em alguns minutos.');
}
async function textToImage(prompt,token,say){
 say('Desenhando a referência…');
 try{
  const d=await call(IMAGE,'/infer',{prompt:'single full body 3D asset of '+prompt+', centered, whole object visible, plain white background, studio lighting',seed:0,randomize_seed:true,width:768,height:768,num_inference_steps:4},token);
  const url=find(d,/\.(png|jpe?g|webp)/i);
  if(!url)throw new Error('sem imagem');
  return await (await fetch(url)).blob();
 }catch(e){throw explain(e)}
}
async function imageTo3D(blob,{texture=false,token='',say=()=>{}}){
 say('Enviando para o gerador 3D…');
 let last;
 for(const space of SHAPE){
  try{
   say('Modelando em 3D. Pode levar alguns minutos…');
   const d=await call(space,texture?'/generation_all':'/shape_generation',{image:lib.handle_file(blob),steps:30,guidance_scale:5,seed:1234,randomize_seed:true,octree_resolution:256,check_box_rembg:true,num_chunks:8000},token);
   const files=[];(function walk(x){if(!x||typeof x!=='object')return;if(typeof x.url==='string'&&/\.glb/i.test(x.url))files.push(x.url);else Object.values(x).forEach(walk)})(d);
   if(!files.length)throw new Error('sem arquivo 3D');
   return files[files.length-1];
  }catch(e){last=e;if(quota(e))break}
 }
 throw explain(last);
}
window.LotusAI={
 generators:[
  {name:'Hunyuan3D 2',url:'https://tencent-hunyuan3d-2.hf.space'},
  {name:'Hunyuan3D 2.1',url:'https://tencent-hunyuan3d-2-1.hf.space'},
  {name:'TRELLIS',url:'https://trellis-community-trellis.hf.space'}
 ],
 async create({blob,prompt,texture,token,say}){
  lib=lib||await import(LIB);
  if(!blob)blob=await textToImage(prompt,token,say);
  return imageTo3D(blob,{texture,token,say});
 }
};
window.dispatchEvent(new Event('lotus-ai'));
})();
