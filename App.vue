<script setup>
import {ref,computed,onMounted,nextTick} from 'vue'
const zh=ref(false),items=ref([]),index=ref(0),dialog=ref(),player=ref(),error=ref(false)
const current=computed(()=>items.value[index.value])
const tr=(pt,cn)=>zh.value?cn:pt
const name=p=>tr(p.pt,p.zh)
function toggle(){zh.value=!zh.value;document.documentElement.lang=tr('pt-BR','zh-CN')}
function open(p){index.value=items.value.indexOf(p);error.value=false;dialog.value.showModal();nextTick(()=>player.value?.play().catch(()=>{}))}
onMounted(async()=>{items.value=await (await fetch('./products.json')).json()})
</script>
<template>
<header><nav><a class="brand" href="#top"><svg width="28" height="28" viewBox="0 0 28 28" fill="currentColor"><path d="M1 22V6l6-4v11l12-7v7L1 24zm8 0 18-10v11l-6 4v-6l-12 6z"/></svg>Huasheng</a>
<a href="#top">{{tr('Produtos','产品')}}</a><a href="#videos">{{tr('Montagem','组装视频')}}</a>
<button class="lang" @click="toggle"><svg width="18" height="18" viewBox="0 0 20 20" fill="none" stroke="currentColor"><circle cx="10" cy="10" r="8.5"/><ellipse cx="10" cy="10" rx="4" ry="8.5"/><path d="M2 10h16"/></svg>{{tr('中文','PT-BR')}}</button></nav></header>
<main v-if="current" id="top">
<section class="hero"><div class="wrap">
<div class="copy"><small>{{current.demo?tr('Produto de demonstração','示例产品'):tr('Coleção Brasil','巴西系列')}}</small>
<h1>{{name(current)}}</h1>
<p>{{current.demo?tr('Duas superfícies. Quatro pés.','双层台面，四根支柱。'):tr(current.descriptionPt,current.descriptionZh)}}</p>
<button class="watch" v-if="current.video" @click="open(current)"><i/>{{tr('Ver montagem','观看组装视频')}}</button>
<a v-else href="#videos">{{tr('Guia de montagem','组装指南')}} ↓</a>
</div>
<img :src="current.image" :alt="name(current)">
</div>
<div class="dots" v-if="items.length>1"><button v-for="(p,i) in items" :key="p.id" :class="{active:index===i}" :aria-label="name(p)" @click="index=i"></button></div>
</section>
<section id="videos"><h2>{{tr('Guias de montagem','组装指南')}}</h2>
<article v-for="p in items" :key="p.id"><img :src="p.image" alt=""><div><h3>{{name(p)}}</h3><span>{{p.demo?tr('Vídeo de demonstração','示例视频'):tr('Montagem passo a passo','分步组装')}}</span></div>
<button class="play" v-if="p.video" @click="open(p)" :aria-label="tr('Assistir ','播放')+name(p)"><i/></button><span v-else>{{tr('Em breve','即将上线')}}</span></article>
</section>
<dialog ref="dialog" @close="player?.pause()" @click.self="dialog.close()"><div class="panel"><button class="close" :aria-label="tr('Fechar','关闭')" @click="dialog.close()">×</button>
<h3>{{name(current)}}</h3>
<video v-if="current.video" ref="player" :key="current.id" :src="current.video" :poster="current.image" controls playsinline preload="none" @error="error=true"></video>
<p v-if="error">{{tr('Vídeo indisponível.','视频暂时无法播放。')}}</p>
<ol v-if="current.steps"><li v-for="s in current.steps[+zh]" :key="s">{{s}}</li></ol>
</div></dialog>
</main>
</template>
