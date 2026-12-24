(()=>{
'use strict';
const FORMAT=`Você é um modelador 3D profissional que trabalha como no Blender, montando o modelo com peças. Responda somente um JSON:
{"name":"nome curto","parts":[{"n":"nome","s":"forma","d":[],"pts":[],"p":[x,y,z],"r":[graus x,y,z],"k":[escala x,y,z],"c":"#rrggbb","m":"matte|gloss|metal|glass|glow","mirror":false}]}
Eixos: Y para cima, a frente olha para +Z, chão em y=0, altura total perto de 2.
Formas (centradas na origem antes de r e p):
sphere d=[raio], use k para elipsoides
box d=[largura,altura,profundidade,raio_da_borda]
cylinder d=[raio_topo,raio_base,altura], topo 0 vira cone
capsule d=[raio,comprimento_reto]
torus d=[raio,espessura,arco_graus], no plano XY
lathe pts=[[raio,y],...] de baixo para cima
tube pts=[[x,y,z],...] d=[raio_inicial,raio_final]
extrude pts=[[x,y],...] d=[espessura,chanfro]
mirror=true cria a cópia espelhada em X (modele só o lado +X).
Regras: {N} peças; todas se encostam ou se sobrepõem; capriche na silhueta, nas proporções, no rosto, nas mãos e nos detalhes; pense também nas costas do modelo; use lathe, tube e extrude nas formas orgânicas.`;
const PROVIDERS=[
 {id:'gemini',name:'Gemini (tem plano grátis)',type:'gemini',url:'https://generativelanguage.googleapis.com/v1beta',keys:'https://aistudio.google.com/apikey'},
 {id:'openrouter',name:'OpenRouter (várias IAs)',type:'openai',url:'https://openrouter.ai/api/v1',keys:'https://openrouter.ai/keys'}
];
async function request(p,path,key,body){
 const headers={'Content-Type':'application/json'};
 if(p.type==='gemini')headers['x-goog-api-key']=key;
 else if(p.type==='claude'){headers['x-api-key']=key;headers['anthropic-version']='2023-06-01';headers['anthropic-dangerous-direct-browser-access']='true'}
 else headers.Authorization='Bearer '+key;
 let r;
 try{r=await fetch(p.url.replace(/\/+$/,'')+path,{method:body?'POST':'GET',headers,body:body&&JSON.stringify(body)})}
 catch(x){throw new Error('Sem conexão com '+p.name+'. O serviço pode bloquear o uso direto pelo app.')}
 const j=await r.json().catch(()=>({}));
 if(!r.ok){const e=new Error((j.error&&(j.error.message||j.error))||j.message||'erro '+r.status);e.status=r.status;throw e}
 return j;
}
function provider(id,url){
 const p=PROVIDERS.find(x=>x.id===id)||PROVIDERS[0];
 if(p.id!=='custom')return p;
 if(!/^https:\/\//.test(url||''))throw new Error('Informe o endereço da API, começando com https://');
 return {...p,url};
}
const ver=n=>parseFloat((n.match(/(\d+(\.\d+)?)/)||[])[1])||0;
async function models({provider:id,key,url}){
 const p=provider(id,url);
 if(p.type==='gemini'){
  const j=await request(p,'/models?pageSize=200',key);
  return j.models.filter(m=>(m.supportedGenerationMethods||[]).includes('generateContent')&&/gemini-[\d.]+-(flash|pro)/.test(m.name)&&!/image|tts|live|audio|embed|robotics|computer/.test(m.name))
   .map(m=>m.name.replace('models/','')).sort((a,b)=>/pro|lite/.test(a)-/pro|lite/.test(b)||/preview|exp/.test(a)-/preview|exp/.test(b)||ver(b)-ver(a));
 }
 const j=await request(p,'/models'+(p.type==='claude'?'?limit=100':''),key);
 let list=(j.data||[]).map(m=>m.id).filter(n=>!/embed|whisper|tts|audio|realtime|transcribe|moderation|dall|image|video|guard|ocr|search/i.test(n));
 if(p.id==='openrouter')list.sort((a,b)=>b.endsWith(':free')-a.endsWith(':free'));
 else if(p.id==='openai')list=list.filter(n=>/^(gpt|o\d)/.test(n)).sort().reverse();
 return list;
}
async function send(p,key,name,text,image){
 if(p.type==='gemini'){
  const parts=[{text}];if(image)parts.push({inline_data:{mime_type:image.type,data:image.data}});
  const j=await request(p,'/models/'+name+':generateContent',key,{contents:[{role:'user',parts}],generationConfig:{responseMimeType:'application/json',maxOutputTokens:32000}});
  return j.candidates[0].content.parts.filter(x=>x.text&&!x.thought).map(x=>x.text).join('');
 }
 if(p.type==='claude'){
  const content=[{type:'text',text}];if(image)content.unshift({type:'image',source:{type:'base64',media_type:image.type,data:image.data}});
  const j=await request(p,'/messages',key,{model:name,max_tokens:16000,messages:[{role:'user',content}]});
  return j.content.filter(x=>x.type==='text').map(x=>x.text).join('');
 }
 const content=image?[{type:'text',text},{type:'image_url',image_url:{url:'data:'+image.type+';base64,'+image.data}}]:text;
 const j=await request(p,'/chat/completions',key,{model:name,messages:[{role:'user',content}]});
 return j.choices[0].message.content;
}
function parse(t){
 let o;try{o=JSON.parse(t.slice(t.indexOf('{'),t.lastIndexOf('}')+1))}catch(e){throw new Error('A IA respondeu fora do formato. Tente outra IA ou o modo Detalhado.')}
 if(!Array.isArray(o.parts)||!o.parts.length)throw new Error('A IA não criou peças.');
 return o;
}
async function model({provider:id,key,url,name,fast,prompt,image,current,style}){
 const p=provider(id,url);
 let text=FORMAT.replace('{N}',fast?'de 20 a 40':'de 60 a 120')+'\nEstilo: '+style+'\n';
 if(current)text+='Modelo atual: '+JSON.stringify(current)+'\nFaça este ajuste e devolva o modelo completo: '+prompt;
 else if(image)text+='Recrie em 3D o personagem ou objeto principal da imagem, fiel às formas, proporções e cores. Ignore o fundo. '+(prompt?'Pedido: '+prompt:'');
 else text+='Crie: '+prompt;
 let names=name?[name]:await models({provider:id,key,url});
 if(!name){
  if(p.type==='gemini'&&fast)names.sort((a,b)=>/lite/.test(b)-/lite/.test(a));
  if(p.id==='openrouter')names=names.filter(n=>n.endsWith(':free'));
  if(p.type!=='gemini'&&p.id!=='openrouter')throw new Error('Toque em Carregar modelos e escolha um.');
 }
 let last;
 for(const n of names.slice(0,4)){
  try{return parse(await send(p,key,n,text,current?null:image))}
  catch(e){last=e;if([401,403].includes(e.status))break}
 }
 if(!last)throw new Error('Nenhum modelo disponível.');
 if(last.status===429)throw new Error('Limite dessa IA atingido. Espere um pouco ou troque de IA.');
 if(last.status===402)throw new Error('Essa IA está sem créditos na sua conta.');
 if([401,403].includes(last.status))throw new Error('Chave recusada: '+last.message);
 throw new Error(last.message);
}
function merge(spec,c){
 const parts=spec.parts.slice(),ok=x=>x&&typeof x.s==='string';
 let n=0;
 (c.replace||[]).forEach(r=>{if(r&&parts[r.i]&&ok(r.part)){parts[r.i]=r.part;n++}});
 const drop=new Set((c.remove||[]).filter(i=>parts[i]));
 if(drop.size>spec.parts.length*.2)drop.clear();
 const add=(c.add||[]).filter(ok).slice(0,60);
 if(!(n+drop.size+add.length))throw new Error('sem melhorias');
 return {name:spec.name,parts:parts.filter((x,i)=>!drop.has(i)).concat(add)};
}
async function freeModels(key,vision){
 const j=await request(PROVIDERS[1],'/models',key);
 const sees=m=>((m.architecture&&m.architecture.input_modalities)||[]).includes('image');
 return (j.data||[]).filter(m=>m.id.endsWith(':free')&&!/embed|guard|audio|safety|rerank/i.test(m.id))
  .sort((a,b)=>(vision?sees(b)-sees(a):0)||(b.context_length||0)-(a.context_length||0)).map(m=>({id:m.id,vision:sees(m)}));
}
const limit=(p,ms)=>Promise.race([p,new Promise((_,no)=>setTimeout(()=>no(new Error('demorou demais')),ms))]);
async function improve({key,spec,prompt,image,style}){
 const list=await freeModels(key,!!image);
 const text=FORMAT.replace('{N}','várias')+'\nEstilo: '+style+'\nVocê agora é o revisor. O modelo abaixo foi feito por outra IA'+(image?', a partir da imagem anexada':'')+(prompt?'. Pedido do usuário: '+prompt:'')+
  '.\nMelhore proporções, peças soltas, cores, rosto, mãos, costas e detalhes. NÃO devolva o modelo inteiro. Devolva somente o JSON {"replace":[{"i":indice,"part":{peça}}],"add":[{peça}],"remove":[indices]}.\nPeças, com índice começando em 0:\n'+JSON.stringify(spec.parts.map((p,i)=>({i,...p})));
 let last=new Error('nenhum modelo grátis disponível');
 for(const m of list.slice(0,3)){
  try{
   const t=await limit(send(PROVIDERS[1],key,m.id,text,m.vision?image:null),150000);
   return {spec:merge(spec,JSON.parse(t.slice(t.indexOf('{'),t.lastIndexOf('}')+1))),by:m.id};
  }catch(x){last=x;if([401,403].includes(x.status))break}
 }
 throw last;
}
window.LotusAI={version:8,create:o=>model({...o,provider:'gemini'}),improve};
window.dispatchEvent(new Event('lotus-ai'));
})();
