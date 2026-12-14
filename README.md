# G20 Miami – Radar QN

Infografica interattiva sulla foto di famiglia del vertice G20 di Miami (14 dicembre 2026): passando il mouse o toccando un volto compaiono un cerchio sul viso e un'etichetta con nome, età, Paese (con bandiera) e incarico.

- Pagina: https://antoniodelprete10-cloud.github.io/g20-miami/foto-g20/
- Indice con anteprime e snippet: https://antoniodelprete10-cloud.github.io/g20-miami/

## Dati
- `data/leader.csv`: 35 leader (nome, Paese, codice bandiera, incarico, data di nascita). L'età è calcolata al 14 dicembre 2026
- `data/posizioni.csv`: coordinate dei volti sulla foto originale (2576 × 1450 px) e leader associato
- Identificazioni delle posizioni: legenda numerata del Corriere della Sera
- Modalità redazione per riassegnare le posizioni: aggiungere `?modifica` all'indirizzo

## Snippet per il CMS
```html
<iframe src="https://antoniodelprete10-cloud.github.io/g20-miami/foto-g20/" width="100%" height="700" frameborder="0" scrolling="no" title="G20 di Miami, chi c'è nella foto di famiglia"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var O="https://antoniodelprete10-cloud.github.io";var MQ=window.matchMedia("(prefers-color-scheme:dark)");function frames(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(f){return(f.getAttribute("src")||"").indexOf(O+"/")===0;});}function theme(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:(MQ.matches?"dark":"light");}function bgOf(el){for(;el&&el.nodeType===1;el=el.parentElement){var c=getComputedStyle(el).backgroundColor;if(c&&c !=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(c))return c;}return null;}function send(f){try{f.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:theme(),bg:bgOf(f.parentElement)},O);}catch(e){}}function sendAll(){frames().forEach(send);}window.addEventListener("message",function(e){if(e.origin !==O)return;var d=e.data;if(!d||d.sentinel !=="radar-qn"||d.type !=="height")return;frames().forEach(function(f){if(f.contentWindow !==e.source)return;var h=Math.ceil(+d.height);if(h > 0&&20000 > h)f.style.height=h+"px";send(f);});});new MutationObserver(function(){sendAll();setTimeout(sendAll,400);}).observe(document.documentElement,{attributes:true,attributeFilter:["data-theme"]});if(MQ.addEventListener)MQ.addEventListener("change",sendAll);})();
</script>
```
