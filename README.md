(()=>{
'use strict';
const API='https://generativelanguage.googleapis.com/v1beta/';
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
Regras: de 40 a 120 peças; todas se encostam ou se sobrepõem; capriche na silhueta, nas proporções, no rosto, nas mãos e nos detalhes; pense também nas costas do modelo; use lathe, tube e extrude nas formas orgânicas.`;
async function request(path,key,body){
 const r=await fetch(API+path,{method:body?'POST':'GET',headers:{'x-goog-api-key':key,'Content-Type':'application/json'},body:body&&JSON.stringify(body)});
 const j=await r.json().catch(()=>({}));
 if(!r.ok){const e=new Error(j.error&&j.error.message||'erro '+r.status);e.status=r.status;throw e}
 return j;
}
async function models(key){
 const j=await request('models?pageSize=200',key);
 const ver=n=>parseFloat((n.match(/gemini-(\d+(\.\d+)?)/)||[])[1])||0;
 return j.models.filter(m=>(m.supportedGenerationMethods||[]).includes('generateContent')&&/gemini-[\d.]+-flash/.test(m.name)&&!/image|tts|live|audio|embed|robotics|computer/.test(m.name))
  .map(m=>m.name).sort((a,b)=>/lite/.test(a)-/lite/.test(b)||/preview|exp/.test(a)-/preview|exp/.test(b)||ver(b)-ver(a)).slice(0,6);
}
function parse(t){
 const o=JSON.parse(t.slice(t.indexOf('{'),t.lastIndexOf('}')+1));
 if(!Array.isArray(o.parts)||!o.parts.length)throw new Error('sem peças');
 return o;
}
async function model({key,prompt,image,current,style,say}){
 let text=FORMAT+'\nEstilo: '+style+'\n';
 if(current)text+='Modelo atual: '+JSON.stringify(current)+'\nFaça este ajuste e devolva o modelo completo: '+prompt;
 else if(image)text+='Recrie em 3D o personagem ou objeto principal da imagem, fiel às formas, proporções e cores. Ignore o fundo. '+(prompt?'Pedido: '+prompt:'');
 else text+='Crie: '+prompt;
 const parts=[{text}];
 if(image&&!current)parts.push({inline_data:{mime_type:image.type,data:image.data}});
 let last;
 try{
  for(const name of await models(key)){
   say('Modelando…');
   try{
    const j=await request(name+':generateContent',key,{contents:[{role:'user',parts}],generationConfig:{responseMimeType:'application/json',maxOutputTokens:32000}});
    return parse(j.candidates[0].content.parts.filter(p=>p.text&&!p.thought).map(p=>p.text).join(''));
   }catch(e){last=e;if([400,401,403].includes(e.status))break}
  }
 }catch(e){last=e}
 const s=last&&last.status;
 if(s===400||s===401||s===403)throw new Error('O Google recusou a chave: '+last.message);
 if(s===429)throw new Error('Limite grátis atingido. Espere um pouco e tente de novo.');
 throw new Error('Não deu certo: '+(last?last.message:'nenhum modelo disponível'));
}
window.LotusAI={version:6,model};
window.dispatchEvent(new Event('lotus-ai'));
})();
