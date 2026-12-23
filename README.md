/* Forja AI: roda no próprio aparelho, sem chave e sem cota.
   Precisa de internet para baixar os modelos (depois ficam no cache do navegador, se ele permitir). */
(()=>{
'use strict';
const LLM_URL='https://cdn.jsdelivr.net/npm/@mlc-ai/web-llm@0.2.84/+esm';
const TF_URL='https://cdn.jsdelivr.net/npm/@huggingface/transformers@3.7.5';
const MODELS={leve:'Qwen2.5-0.5B-Instruct',forte:'Qwen2.5-1.5B-Instruct'};
let engine=null,engineId='',depthPipe=null,progress=()=>{};

const SYSTEM=`Você é um modelador 3D. Responda só com JSON:
{"name":"nome","parts":[{"n":"peça","s":"sphere|box|cylinder|capsule|torus|tube|extrude|lathe","d":[],"pts":[],"p":[x,y,z],"r":[x,y,z],"c":"#rrggbb","m":"matte|gloss|metal|glass|glow","mirror":false}]}
Y é para cima, frente em +Z, chão em y=0, altura perto de 2.
d: sphere=[raio]; box=[largura,altura,prof,borda]; cylinder=[raioTopo,raioBase,altura]; capsule=[raio,comprimento]; torus=[raio,espessura]; tube=[raioInicial,raioFinal] com pts 3D; extrude=[espessura] com pts 2D; lathe usa pts [raio,y].
mirror=true copia a peça para o outro lado em X. Use de 10 a 40 peças encostadas umas nas outras.`;
const EX_USER='Crie: um cogumelo';
const EX_AI='{"name":"cogumelo","parts":[{"n":"caule","s":"cylinder","d":[0.25,0.35,1],"p":[0,0.5,0],"c":"#f1e6d0","m":"matte"},{"n":"chapeu","s":"lathe","pts":[[0,0],[0.9,0.05],[0.75,0.45],[0.4,0.7],[0,0.8]],"p":[0,0.95,0],"c":"#c8362f","m":"gloss"},{"n":"pinta","s":"sphere","d":[0.12],"p":[0.4,1.55,0.35],"c":"#ffffff","m":"matte","mirror":true},{"n":"olho","s":"sphere","d":[0.06],"p":[0.12,0.65,0.3],"c":"#222222","m":"gloss","mirror":true}]}';

async function loadText(size){
 if(!navigator.gpu)throw new Error('Este navegador não tem WebGPU. Use um Chrome ou Edge atualizado em um aparelho compatível.');
 const gpu=await navigator.gpu.requestAdapter();
 if(!gpu)throw new Error('A placa de vídeo deste aparelho não foi liberada para o navegador (WebGPU).');
 const id=MODELS[size]+(gpu.features.has('shader-f16')?'-q4f16_1-MLC':'-q4f32_1-MLC');
 if(engine&&engineId===id)return;
 const web=await import(LLM_URL);
 if(engine){await engine.unload();engine=null}
 engine=await web.CreateMLCEngine(id,{initProgressCallback:r=>progress('Carregando IA de texto: '+Math.round(r.progress*100)+'%')});
 engineId=id;
}
function parse(text){
 const a=text.indexOf('{'),b=text.lastIndexOf('}');
 const o=JSON.parse(text.slice(a,b+1).replace(/,\s*([}\]])/g,'$1'));
 if(!o||!Array.isArray(o.parts))throw new Error('sem peças');
 o.parts=o.parts.filter(p=>p&&typeof p.s==='string'&&Array.isArray(p.p||[0,0,0]));
 if(!o.parts.length)throw new Error('sem peças');
 return o;
}
async function generate({description,style='',current=null,size='forte'}){
 await loadText(size);
 const ask=current?'Modelo atual: '+JSON.stringify(current)+'\nAjuste pedido: '+description:'Crie: '+description;
 for(let t=1;t<=3;t++){
  progress('A IA está modelando (tentativa '+t+' de 3)…');
  const r=await engine.chat.completions.create({
   messages:[{role:'system',content:SYSTEM+'\nEstilo: '+style},{role:'user',content:EX_USER},{role:'assistant',content:EX_AI},{role:'user',content:ask}],
   temperature:.3+t*.15,max_tokens:2200,response_format:{type:'json_object'}});
  try{return parse(r.choices[0].message.content)}catch(e){}
 }
 throw new Error('A IA não gerou um modelo válido. Descreva de forma mais simples.');
}
async function depth(img){
 progress('Carregando IA de foto…');
 if(!depthPipe){
  const tf=await import(TF_URL);
  const make=device=>tf.pipeline('depth-estimation','onnx-community/depth-anything-v2-small',{device,dtype:device==='webgpu'?'fp32':'q8',
   progress_callback:p=>{if(p.status==='progress')progress('Baixando IA de foto: '+Math.round(p.progress)+'%')}});
  try{depthPipe=await make(navigator.gpu?'webgpu':'wasm')}catch(e){depthPipe=await make('wasm')}
 }
 progress('Analisando a profundidade da foto…');
 const cv=document.createElement('canvas'),k=Math.min(1,770/Math.max(img.width,img.height));
 cv.width=img.width*k;cv.height=img.height*k;cv.getContext('2d').drawImage(img,0,0,cv.width,cv.height);
 const {depth:d}=await depthPipe(cv.toDataURL('image/png'));
 const out=document.createElement('canvas');out.width=d.width;out.height=d.height;
 const x=out.getContext('2d'),im=x.createImageData(d.width,d.height);
 for(let i=0;i<d.width*d.height;i++){const v=d.data[i*d.channels];im.data.set([v,v,v,255],i*4)}
 x.putImageData(im,0,0);return out;
}
window.ForjaAI={generate,depth,onProgress:f=>progress=f};
window.dispatchEvent(new Event('forja-ai'));
})();
