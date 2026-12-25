<script setup>
import {ref,computed,onMounted,onUnmounted} from 'vue'
import diagram from './diagram.svg?raw'
const zh=ref(false),items=ref([]),index=ref(0),tone=ref(0),progress=ref(0),running=ref(false)
const current=computed(()=>items.value[index.value])
const tr=(pt,cn)=>zh.value?cn:pt
const name=p=>tr(p.pt,p.zh)
const finishes=computed(()=>[tr('Mel','蜂蜜色'),tr('Nogueira','胡桃色'),tr('Grafite','石墨色')])
function toggle(){zh.value=!zh.value;document.documentElement.lang=tr('pt-BR','zh-CN')}
let frame
function stop(){cancelAnimationFrame(frame);running.value=false}
function play(){
 if(running.value)return stop()
 if(progress.value>=100)progress.value=0
 const start=performance.now()-progress.value*40
 running.value=true
 function step(time){
  progress.value=Math.min(100,Math.max(0,(time-start)/40))
  if(progress.value<100)frame=requestAnimationFrame(step)
  else stop()
 }
 frame=requestAnimationFrame(step)
}
onUnmounted(stop)
onMounted(async()=>{items.value=await (await fetch('./products.json')).json()})
</script>
<template>
<header><nav><a class="brand" href="#top"><svg width="28" height="28" viewBox="0 0 28 28" fill="currentColor"><path d="M1 22V6l6-4v11l12-7v7L1 24zm8 0 18-10v11l-6 4v-6l-12 6z"/></svg>Huasheng</a>
<a href="#top">{{tr('Visão geral','概览')}}</a>
<a href="#details">{{tr('Detalhes','产品细节')}}</a>
<a v-if="current?.demo" href="#assembly">{{tr('Montagem','结构演示')}}</a>
<button class="lang" @click="toggle">◎　{{tr('中文','PT-BR')}}</button></nav></header>
<main v-if="current" id="top" :class="'tone'+tone">
<section class="hero"><div class="wrap">
<div class="copy">
<small>{{current.demo?tr('Modelo de demonstração','示例产品'):tr('Coleção Brasil','巴西系列')}}</small>
<h1>{{name(current)}}</h1>
<p>{{tr(current.descriptionPt,current.descriptionZh)}}</p>
<div class="colors" v-if="current.demo">
<button v-for="(f,i) in finishes" :key="i" :aria-pressed="tone===i" :aria-label="f" @click="tone=i"></button>{{finishes[tone]}}
</div>
<a class="cta" href="#details">{{tr('Ver detalhes','查看细节')}} <span>↓</span></a>
</div>
<div class="art" :class="{shadow:current.demo}"><img :src="current.image" :alt="name(current)" fetchpriority="high"></div>
</div></section>
<section id="details">
<h2>{{tr('De perto.','近看细节。')}}</h2>
<div v-if="current.demo" class="grid">
<article><h3>{{tr('Tampo circular','圆形台面')}}</h3><p>{{tr('Bordas suaves e veios em destaque.','圆润边沿，清晰木纹。')}}</p><img :src="current.image" alt=""></article>
<article><h3>{{tr('Prateleira inferior','下层置物空间')}}</h3><p>{{tr('Mais espaço sem ocupar mais chão.','多一层收纳，不多占地。')}}</p><img :src="current.image" alt=""></article>
</div>
<div v-else class="grid"><a v-for="(p,i) in items" :key="p.id" href="#top" @click="index=i"><img :src="p.image" :alt="name(p)">{{name(p)}}</a></div>
</section>
<section v-if="current.demo" id="assembly">
<div><small>{{tr('Montagem ilustrativa','结构示意')}}</small>
<h2>{{tr('Peça por peça.','拆开看，一目了然。')}}</h2>
<p>{{progress<50?tr('01　Encaixe os quatro suportes.','01　将四根支柱装入底板。'):tr('02　Posicione o tampo.','02　对齐并放上台面。')}}</p>
<div class="controls"><button @click="play">{{running?tr('Pausar','暂停'):progress>=100?tr('Repetir','重播'):tr('Animar','播放动画')}}</button>
<input type="range" :aria-label="tr('Montagem','组装进度')" v-model.number="progress" @input="stop"></div></div>
<div class="diagram" :style="{'--legs':Math.min(1,progress/50)*47+'px','--top':Math.max(0,progress/50-1)*123+'px'}" v-html="diagram"></div>
</section>
</main>
<footer>Huasheng Brasil <a href="#top">{{tr('Voltar ao topo','回到顶部')}} ↑</a></footer>
</template>
