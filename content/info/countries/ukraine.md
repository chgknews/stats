---
title: Украина
weight: 1
bookToC: false
---

# Украина

Чемпионаты Украины проводятся с 1995 года. Статистика ещё в процессе сбора.

<style>
.country-tab-bar{display:flex;flex-wrap:wrap;gap:.25rem .15rem;margin:1.25rem 0 1rem;border-bottom:1px solid color-mix(in srgb,currentColor 35%,transparent)}
.country-tab-bar button{appearance:none;background:none;border:0;border-bottom:2px solid transparent;margin-bottom:-1px;padding:.45rem .85rem;cursor:pointer;font:inherit;color:inherit}
.country-tab-bar button.is-active{border-bottom-color:currentColor;font-weight:600}
.country-tab-hide-until-ready~*:not(.country-always-visible){display:none}
</style>
<script>
(function(){
function wrapTabs(){
  var starts=document.querySelectorAll(".country-tab-start");
  if(!starts.length)return;
  starts.forEach(function(start){
    var id=start.getAttribute("data-tab");
    var panel=document.createElement("div");
    panel.className="country-tab-panel";
    panel.id="country-tab-"+id;
    panel.setAttribute("role","tabpanel");
    var node=start.nextSibling;
    while(node){
      var next=node.nextSibling;
      if(node.nodeType===1&&node.classList&&node.classList.contains("country-tab-end")){
        node.remove();
        break;
      }
      if(node.nodeType===1&&node.classList&&node.classList.contains("country-tab-start"))break;
      panel.appendChild(node);
      node=next;
    }
    start.parentNode.insertBefore(panel,start);
    start.remove();
  });
  var hide=document.querySelector(".country-tab-hide-until-ready");
  if(hide)hide.remove();
  var buttons=document.querySelectorAll(".country-tab-bar [data-tab]");
  function show(id){
    document.querySelectorAll(".country-tab-panel").forEach(function(p){
      p.hidden=p.id!=="country-tab-"+id;
    });
    buttons.forEach(function(b){
      var on=b.getAttribute("data-tab")===id;
      b.classList.toggle("is-active",on);
      b.setAttribute("aria-selected",on?"true":"false");
    });
  }
  buttons.forEach(function(b){
    b.addEventListener("click",function(){show(b.getAttribute("data-tab"));});
  });
  function findTarget(hash){
    if(!hash)return null;
    function match(root){
      if(!root)return null;
      var el=root.getElementById?root.getElementById(hash):null;
      if(el)return el;
      if(root.querySelector){
        try{
          el=root.querySelector('[id="'+hash+'"], [name="'+hash+'"]');
          if(el)return el;
        }catch(e){}
      }
      var named=(root.getElementsByName?root.getElementsByName(hash):[]);
      if(named&&named.length)return named[0];
      return null;
    }
    var visible=document.querySelector(".country-tab-panel:not([hidden])");
    var el=match(visible)||match(document);
    if(el)return el;
    try{
      var decoded=decodeURIComponent(hash);
      if(decoded!==hash){
        hash=decoded;
        visible=document.querySelector(".country-tab-panel:not([hidden])");
        return match(visible)||match(document);
      }
    }catch(e){}
    return null;
  }
  function tabFromHash(){
    var hash=(location.hash||"").replace(/^#/,"");
    if(!hash)return buttons[0]&&buttons[0].getAttribute("data-tab");
    if(document.getElementById("country-tab-"+hash))return hash;
    var el=findTarget(hash);
    if(el){
      var panel=el.closest(".country-tab-panel");
      if(panel&&panel.id.indexOf("country-tab-")===0)return panel.id.slice("country-tab-".length);
    }
    return buttons[0]&&buttons[0].getAttribute("data-tab");
  }
  function reveal(){
    show(tabFromHash());
    var el=findTarget((location.hash||"").replace(/^#/,""));
    if(el)window.requestAnimationFrame(function(){el.scrollIntoView();});
  }
  reveal();
  window.addEventListener("hashchange",reveal);
}
if(document.readyState==="loading")document.addEventListener("DOMContentLoaded",wrapTabs);
else wrapTabs();
})();
</script>
<nav class="country-tab-bar" role="tablist"><button type="button" role="tab" class="is-active" data-tab="teams" aria-selected="true">Команды</button><button type="button" role="tab" data-tab="players" aria-selected="false">Игроки</button><button type="button" role="tab" data-tab="game-chgk" aria-selected="false">Турниры по ЧГК</button><button type="button" role="tab" data-tab="game-brain" aria-selected="false">Турниры по БР</button><button type="button" role="tab" data-tab="game-ek" aria-selected="false">Турниры по ЭК</button><button type="button" role="tab" data-tab="game-ssi" aria-selected="false">Турниры по ССИ</button><button type="button" role="tab" data-tab="missing-data" aria-selected="false">Проблемы</button><button type="button" role="tab" data-tab="sources" aria-selected="false">Источники и благодарности</button></nav>
<div class="country-tab-hide-until-ready"></div>
<div class="country-tab-start" data-tab="teams"></div>

<a id="teams"></a>

<table>
<thead>
<tr><th rowspan="2">Команда</th><th rowspan="2">Город</th><th colspan="4" style="text-align:center">Все медали</th><th colspan="3" style="text-align:center">ЧГК</th><th colspan="3" style="text-align:center">БР</th><th colspan="3" style="text-align:center">ЭК</th></tr>
<tr><th>I</th><th>II</th><th>III</th><th>∑</th><th>I</th><th>II</th><th>III</th><th>I</th><th>II</th><th>III</th><th>I</th><th>II</th><th>III</th></tr>
</thead>
<tbody>
<tr>
<td><a href="https://rating.chgk.info/teams/210">Команда Данько (От Винта — Братья по фазе / От Винта - Братья по фазе)</a></td>
<td>Харьков</td>
<td>11</td>
<td>3</td>
<td>3</td>
<td>17</td>
<td>3</td>
<td>1</td>
<td>1</td>
<td>4</td>
<td>1</td>
<td>1</td>
<td>4</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/540">Стирол</a></td>
<td>Горловка</td>
<td>5</td>
<td>3</td>
<td>3</td>
<td>11</td>
<td>3</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>1</td>
<td>2</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/200">Судоходство (ОНУ им. Мечникова / ОГУ)</a></td>
<td>Одесса</td>
<td>2</td>
<td>4</td>
<td>2</td>
<td>8</td>
<td>1</td>
<td>4</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/316">Мінус один (Минус один)</a></td>
<td>Киев</td>
<td>5</td>
<td>1</td>
<td>1</td>
<td>7</td>
<td>4</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/28673">Команда Мороховского</a></td>
<td>Одесса</td>
<td>2</td>
<td>3</td>
<td>1</td>
<td>6</td>
<td>2</td>
<td>3</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/26956">Приматы (StarSoft — Приматы)</a></td>
<td>Днепр</td>
<td>1</td>
<td>3</td>
<td>2</td>
<td>6</td>
<td>1</td>
<td>2</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/230">Команда Евгении Канищевой</a></td>
<td>Симферополь</td>
<td>2</td>
<td>1</td>
<td>1</td>
<td>4</td>
<td>2</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/27448">Keisecker</a></td>
<td>Киев</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>3</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/2205">ХИИТ — 2000 (ХИИТ - 2000)</a></td>
<td>Харьков</td>
<td>1</td>
<td>1</td>
<td>1</td>
<td>3</td>
<td>1</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/308">Номер 6</a></td>
<td>Донецк</td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>3</td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/383">Клинков — Золотая амфора (Тёмная лошадка — Золотая амфора)</a></td>
<td>Киев</td>
<td>0</td>
<td>3</td>
<td>0</td>
<td>3</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>3</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/29247">Порт Южный</a></td>
<td>Одесса</td>
<td>0</td>
<td>0</td>
<td>3</td>
<td>3</td>
<td>0</td>
<td>0</td>
<td>3</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/29640">Сливки</a></td>
<td>Харьков</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/1955">Феникс</a></td>
<td>Одесса</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/26955">Сливки — Форс-Мажор</a></td>
<td>Харьков</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/85771">senes</a></td>
<td>Киев</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/192">Гамбринус</a></td>
<td>Одесса</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td>Мегабобры</td>
<td>Киев</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/761">Объектив</a></td>
<td>Харьков</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/26958">Бандерлоги (26958)</a></td>
<td>Днепр</td>
<td>0</td>
<td>0</td>
<td>2</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/29830">Футбол</a></td>
<td>Киев</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/202">ОК</a></td>
<td>Харьков</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/1472">Первая столица</a></td>
<td>Харьков</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/26969">Проект Геркулес</a></td>
<td>Новоукраинка</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/54613">Зненацька</a></td>
<td>Одесса</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/45704">От Винта</a></td>
<td>Харьков</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/255">Барвикс</a></td>
<td>Днепропетровск</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td>БСЭ</td>
<td>Днепропетровск</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
</tr>
<tr>
<td>Коминферн</td>
<td>Кременчуг</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/204">Мания величия</a></td>
<td>Запорожье</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td>Одесса</td>
<td>Одесса</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/4777">Южный Парк</a></td>
<td>Одесса</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/27522">Смажені цвяхи</a></td>
<td>Киев</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td>302-бис</td>
<td>Днепропетровск</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/1075">P.S.</a></td>
<td>Днепропетровск</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/1606">Yellow'ая Subмарина</a></td>
<td>Донецк</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/4199">А-Капелла</a></td>
<td>Николаев</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td>Асгард — МДГУ</td>
<td>Николаев</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td>Имени Тео Уолкотта</td>
<td>Киев</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/1470">От Винта — Zodiak</a></td>
<td>Харьков</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/483">От Винта — Композит</a></td>
<td>Харьков</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/267">Торпедный отсек</a></td>
<td>Донецк</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
</tbody>
</table>

<div class="country-tab-end"></div>
<div class="country-tab-start" data-tab="players"></div>

<a id="players"></a>

<table>
<thead>
<tr><th rowspan="2">Игрок</th><th colspan="4" style="text-align:center">Все медали</th><th colspan="3" style="text-align:center">ЧГК</th><th colspan="3" style="text-align:center">БР</th><th colspan="3" style="text-align:center">ЭК</th><th colspan="3" style="text-align:center">ССИ</th></tr>
<tr><th>I</th><th>II</th><th>III</th><th>∑</th><th>I</th><th>II</th><th>III</th><th>I</th><th>II</th><th>III</th><th>I</th><th>II</th><th>III</th><th>I</th><th>II</th><th>III</th></tr>
</thead>
<tbody>
<tr>
<td><a href="https://rating.chgk.info/player/8852">Вадим Данько</a></td>
<td>9</td>
<td>2</td>
<td>3</td>
<td>14</td>
<td>2</td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>1</td>
<td>4</td>
<td>1</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/10136">Максим Евланов</a></td>
<td>8</td>
<td>2</td>
<td>4</td>
<td>14</td>
<td>2</td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>1</td>
<td>4</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>2</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/5195">Анатолий Вассерман</a></td>
<td>8</td>
<td>5</td>
<td>0</td>
<td>13</td>
<td>2</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>5</td>
<td>2</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/2763">Дмитрий Башук</a></td>
<td>8</td>
<td>2</td>
<td>3</td>
<td>13</td>
<td>2</td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>1</td>
<td>4</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/26016">Владислав Пристинский</a></td>
<td>8</td>
<td>3</td>
<td>1</td>
<td>12</td>
<td>2</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>2</td>
<td>1</td>
<td>1</td>
<td>4</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/22566">Ольга Неумывакина</a></td>
<td>8</td>
<td>2</td>
<td>2</td>
<td>12</td>
<td>2</td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>1</td>
<td>4</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/19990">Антон Мартыненко</a></td>
<td>5</td>
<td>4</td>
<td>0</td>
<td>9</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>4</td>
<td>2</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/18490">Дмитрий Литвинов</a></td>
<td>2</td>
<td>3</td>
<td>3</td>
<td>8</td>
<td>0</td>
<td>2</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>2</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/30260">Евгений Спектор</a></td>
<td>4</td>
<td>2</td>
<td>1</td>
<td>7</td>
<td>4</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/24852">Владимир Печерога</a></td>
<td>3</td>
<td>3</td>
<td>1</td>
<td>7</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>2</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/18053">Борис Левин</a></td>
<td>3</td>
<td>2</td>
<td>2</td>
<td>7</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>2</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/21176">Денис Михалёв</a></td>
<td>2</td>
<td>1</td>
<td>4</td>
<td>7</td>
<td>0</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>2</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/7420">Эдуард Голуб</a></td>
<td>1</td>
<td>2</td>
<td>4</td>
<td>7</td>
<td>1</td>
<td>0</td>
<td>4</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/36398">Евгений Шляхов</a></td>
<td>1</td>
<td>2</td>
<td>3</td>
<td>6</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>2</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/27701">Антон Саввин</a></td>
<td>4</td>
<td>1</td>
<td>0</td>
<td>5</td>
<td>4</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/23740">Владимир Островский</a></td>
<td>4</td>
<td>1</td>
<td>0</td>
<td>5</td>
<td>4</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/20065">Виталий Маруда</a></td>
<td>3</td>
<td>1</td>
<td>1</td>
<td>5</td>
<td>2</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/33357">Игорь Флору</a></td>
<td>3</td>
<td>1</td>
<td>1</td>
<td>5</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/33197">Алексей Филановский</a></td>
<td>2</td>
<td>2</td>
<td>1</td>
<td>5</td>
<td>1</td>
<td>2</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/35124">Алексей Чирков</a></td>
<td>2</td>
<td>0</td>
<td>3</td>
<td>5</td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/15096">Константин Колесник</a></td>
<td>1</td>
<td>3</td>
<td>1</td>
<td>5</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>2</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/10319">Александр Елисаветский</a></td>
<td>1</td>
<td>3</td>
<td>1</td>
<td>5</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/25691">Денис Попов</a></td>
<td>1</td>
<td>2</td>
<td>2</td>
<td>5</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/16799">Александр Кудрявцев</a></td>
<td>1</td>
<td>0</td>
<td>4</td>
<td>5</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>3</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/18809">Татьяна Луговская</a></td>
<td>2</td>
<td>2</td>
<td>0</td>
<td>4</td>
<td>2</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/22331">Константин Науменко</a></td>
<td>2</td>
<td>1</td>
<td>1</td>
<td>4</td>
<td>2</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/9834">Ольга Дубинская</a></td>
<td>2</td>
<td>1</td>
<td>1</td>
<td>4</td>
<td>2</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/23436">Лариса Ольховская</a></td>
<td>2</td>
<td>1</td>
<td>1</td>
<td>4</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/35077">Александр Чижов</a></td>
<td>0</td>
<td>3</td>
<td>1</td>
<td>4</td>
<td>0</td>
<td>3</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/22935">Илья Новиков</a></td>
<td>0</td>
<td>3</td>
<td>1</td>
<td>4</td>
<td>0</td>
<td>2</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/14347">Александр Клейн</a></td>
<td>0</td>
<td>2</td>
<td>2</td>
<td>4</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/23944">Алексей Паевский</a></td>
<td>0</td>
<td>1</td>
<td>3</td>
<td>4</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/19992">Андрей Мартыненко</a></td>
<td>0</td>
<td>1</td>
<td>3</td>
<td>4</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>2</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/66309">Александр Мудрый</a></td>
<td>3</td>
<td>0</td>
<td>0</td>
<td>3</td>
<td>3</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/21631">Ирина Морозовская</a></td>
<td>2</td>
<td>1</td>
<td>0</td>
<td>3</td>
<td>2</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/21137">Кирилл Михайлов</a></td>
<td>2</td>
<td>1</td>
<td>0</td>
<td>3</td>
<td>2</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/9995">Евгений Духопельников</a></td>
<td>2</td>
<td>1</td>
<td>0</td>
<td>3</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/33389">Александр Фомин</a></td>
<td>2</td>
<td>0</td>
<td>1</td>
<td>3</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/16161">Елена Кочемировская</a></td>
<td>2</td>
<td>0</td>
<td>1</td>
<td>3</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/11936">Сергей Зубков</a></td>
<td>2</td>
<td>0</td>
<td>1</td>
<td>3</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/9094">Александр Демяненко</a></td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>3</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/34364">Андрей Цвигун</a></td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>3</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/35877">Богдан Шевченко</a></td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>3</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/28165">Вячеслав Санников</a></td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>3</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/30678">Дмитрий Стрильчук</a></td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>3</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/40201">Ксения Кучерова</a></td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>3</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/3278">Олег Беседин</a></td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>3</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/13305">Евгения Канищева</a></td>
<td>1</td>
<td>1</td>
<td>1</td>
<td>3</td>
<td>1</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/7478">Павел Гольдин</a></td>
<td>1</td>
<td>1</td>
<td>1</td>
<td>3</td>
<td>1</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/35563">Ян Шапиро</a></td>
<td>1</td>
<td>1</td>
<td>1</td>
<td>3</td>
<td>1</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/5224">Тарас Вахрив</a></td>
<td>1</td>
<td>1</td>
<td>1</td>
<td>3</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/19468">Виктория Маландина</a></td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>3</td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/21952">Павел Муха</a></td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>3</td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/10182">Антон Еганов</a></td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>3</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/1936">Галина Бабенко</a></td>
<td>0</td>
<td>3</td>
<td>0</td>
<td>3</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>3</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/19533">Арсен Малиновский</a></td>
<td>0</td>
<td>2</td>
<td>1</td>
<td>3</td>
<td>0</td>
<td>2</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/30030">Олег Соловьёв</a></td>
<td>0</td>
<td>2</td>
<td>1</td>
<td>3</td>
<td>0</td>
<td>2</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/5246">Юрий Вашкулат</a></td>
<td>0</td>
<td>2</td>
<td>1</td>
<td>3</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/12773">Владимир Итыгин</a></td>
<td>0</td>
<td>1</td>
<td>2</td>
<td>3</td>
<td>0</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/79185">Владимир Шевчук</a></td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>2</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/49173">Александр Кондарев</a></td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/35716">Александр Шатух</a></td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/2077">Алексей Баев</a></td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/2089">Алексей Баженов</a></td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/30425">Андрей Стаханов</a></td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/37528">Ася Жаглевская-Баранова</a></td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/15095">Дарья Колесник</a></td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/17064">Игорь Кузьмин</a></td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/49174">Илья Сименко</a></td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/23185">Константин Оверченко</a></td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/34827">Леонид Черненко</a></td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/10946">Николай Жовнер</a></td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/11169">Ольга Новикова</a></td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/10448">Павел Ерёмин</a></td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/25004">Дмитрий Пискун</a></td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/9997">Евгения Духопельникова</a></td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/13252">Елена Каминская</a></td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/14910">Роман Козелов</a></td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/1743">Татьяна Аудерская</a></td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/25005">Инна Пискун</a></td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>2</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/6938">Павел Гербер</a></td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>2</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/29110">Алексей Сильвестров</a></td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/34039">Антон Ходоренко</a></td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/13577">Владислав Карнацевич</a></td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/17127">Дмитрий Кукленко</a></td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/11228">Ольга Зайденварг</a></td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/8850">Андрей Данченко</a></td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/505">Иделия Айзятулова</a></td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/3767">Валерий Болган</a></td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/37617">Александр Камин</a></td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>2</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/31846">Даниил Ткачуковский</a></td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/23331">Ольга Озолина</a></td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/7295">Юлия Цыбульник</a></td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/10176">Виктория Евтушенко</a></td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/9925">Владимир Дудчак</a></td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/130038">Дмитрий Антоненко</a></td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/17034">Егор Кузьменко</a></td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/7496">Катерина Коциевская</a></td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/28263">Денис Сарканич</a></td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/8532">Евгений Гурт</a></td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/16499">Людмила Харченко</a></td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/13496">Александр Карачунский</a></td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/20843">Александр Милюков</a></td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/24546">Александр Перский</a></td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/28238">Виктор Саранча</a></td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/29561">Ирина Буковцева</a></td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/25541">Людмила Полякова</a></td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/26574">Сергей Разумов</a></td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/36025">Яна Шепетухина</a></td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/15952">Александра Косолапова</a></td>
<td>0</td>
<td>0</td>
<td>2</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/932">Григорий Алхазов</a></td>
<td>0</td>
<td>0</td>
<td>2</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/36369">Григорий Шлайфер</a></td>
<td>0</td>
<td>0</td>
<td>2</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/16146">Максим Коцюруба</a></td>
<td>0</td>
<td>0</td>
<td>2</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/7666">Сергей Горбунов</a></td>
<td>0</td>
<td>0</td>
<td>2</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/29751">Ярослав Смолянинов</a></td>
<td>0</td>
<td>0</td>
<td>2</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/22896">Алексей Новаков</a></td>
<td>0</td>
<td>0</td>
<td>2</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/8240">Андрей Грищук</a></td>
<td>0</td>
<td>0</td>
<td>2</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/26026">Сергей Приходченко</a></td>
<td>0</td>
<td>0</td>
<td>2</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/23574">Анна Орлова</a></td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/55074">Борис Бурда</a></td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/32585">Владимир Улахович</a></td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/64681">Мария Докучаева</a></td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/16654">Мария Крыленко</a></td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/46459">Михаил Осадчий</a></td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/21632">Роман Морозовский</a></td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/49162">Татьяна Богатырёва</a></td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/5606">Юлия Виноградова</a></td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/21037">Вадим Мирошниченко</a></td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/7014">Дмитрий Гиленко</a></td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/18198">Андрей Ленский</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/36568">Андрей Штефан</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/137018">Виктор Вандинский</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/73105">Елена Болган</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/130019">Оксана Касянчук</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/110308">Сергей Липовец</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/117262">Сергей Черкасов</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/36497">Сергей Шоргин</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/21633">Феликс Морозовский</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/6586">Армен Гамбарян</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/15674">Владимир Корн</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/17557">Денис Кухаренко</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/25515">Денис Поляков</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/14348">Елена Клейн</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/29032">Максим Сидоров</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/30511">Марина Степанова</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/37804">Олег Тарасенко</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/8953">Сергей Дегтярь</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/28549">Сергей Сезин</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/24955">Юрий Пинский</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/18998">Ярослав Лысенко</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/1133">Александр Андросов</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/46788">Александр Мерзликин</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/80025">Александра Малыныч</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/44650">Алексей Востриков</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/58842">Андрей Темников</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/32979">Виталий Фёдоров</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/5328">Дмитрий Великов</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/29516">Дмитрий Слободянюк</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/10503">Евгений Ермалович</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/128239">Елизавета Болотова</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/20150">Максим Масликов</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/109352">Никита Тищенко</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/33924">Ольга Хворова</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/10660">Сергей Ефимов</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/13304">Сергей Канищев</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/52202">Юлия Москалёва</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td>А. Калько</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/1160">Александр Аникин</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/4879">Александр Вакульский</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/7317">Александр Голиков</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/22476">Александр Немировский</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/36639">Александр Шульга</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/1136">Алексей Андрусенко</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/4279">Андрей Брылёв</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/4261">Борис Брукман</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/19676">Борис Маляревич</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/36034">Вадим Шергин</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/15217">Вячеслав Колосов</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/21224">Евгений Михелёв</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/155200">Игорь Цвяк</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/11178">Марина Загребельная</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/26934">Михаил Рогачёв</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/22892">Ольга Новак</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/8854">Татьяна Данько</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
</tbody>
</table>

<div class="country-tab-end"></div>
<div class="country-tab-start" data-tab="game-chgk"></div>

<a id="game-chgk"></a><a id="chgk_contents" name="chgk_contents"></a>

- [XXVIII чемпионат Украины по спортивному ЧГК (2026, на украинском языке)](#chgk_2026)
- [XXVII чемпионат Украины по спортивному ЧГК (2025, на украинском языке)](#chgk_2025)
- [XXVI чемпионат Украины по спортивному ЧГК (2022)](#chgk_2022)
- [XXV чемпионат Украины по спортивному ЧГК (2019)](#chgk_2019)
- [XXIV чемпионат Украины по спортивному ЧГК (2018)](#chgk_2018)
- [XXIII чемпионат Украины по спортивному ЧГК (2017)](#chgk_2017)
- [XV чемпионат Украины по спортивному ЧГК (2009)](#chgk_2009)
- [XIV чемпионат Украины по спортивному ЧГК (2008)](#chgk_2008)
- [XIII чемпионат Украины по спортивному ЧГК (2007)](#chgk_2007)
- [XII чемпионат Украины по спортивному ЧГК (2006)](#chgk_2006)
- [XI чемпионат Украины по спортивному ЧГК (2005)](#chgk_2005)
- [X чемпионат Украины по спортивному ЧГК (2004)](#chgk_2004)
- [IX чемпионат Украины по спортивному ЧГК (2002)](#chgk_2002)
- [VIII чемпионат Украины по спортивному ЧГК (2001)](#chgk_2001)
- [VIII Открытый чемпионат Украины по спортивному ЧГК (2000)](#chgk_2000)
- [VI чемпионат Украины по спортивному ЧГК (1999)](#chgk_1999)
- [V чемпионат Украины по спортивному ЧГК (1998)](#chgk_1998)
- [IV чемпионат Украины по спортивному ЧГК (1997)](#chgk_1997)
- [III чемпионат Украины по спортивному ЧГК (1996)](#chgk_1996)
- [II чемпионат Украины по спортивному ЧГК (1995)](#chgk_1995)


**XXVIII чемпионат Украины по спортивному «Что? Где? Когда?»** прошёл 26–27 сентября 2026 года в онлайне. Вопросы задавались на украинском языке. <a id="chgk_2026"></a>

Победитель: **[«Минус один» (Киев)](https://rating.chgk.info/teams/316)**
- Владимир Островский
- Евгений Спектор
- Антон Саввин
- Александр Мудрый
- Кирилл Михайлов
- Владимир Шевчук

Второе место заняла команда [«Зненацька»](https://rating.chgk.info/teams/54613) (Одесса), третье — [senes](https://rating.chgk.info/teams/85771) (Киев).

Полные результаты можно найти [в этой гуглтаблице](https://docs.google.com/spreadsheets/d/1P5ywN0HqmOd8N6iL2iz9dl6WJqpb5VwxxEP0h4CIoXU/edit?gid=305643130#gid=305643130). Больше информации о турнире — [в этом телеграм-канале](https://t.me/LigaUK/981), [в Facebook](https://www.facebook.com/LUCshchdkofficial/posts/pfbid02keEwSkJyJDg6uBkCfwTQMyYe8Gn7RFmuPw6mAERDNA8fmwPNi8zVeuPdeCKfGCUzl?__cft__[0]=AZg1Ot7xOmFG_TkaLa_QjJUkDRuX7hvLysKZOAk3y0vl4TNZ5QohDDW5fOru5jFAQq4IwYlBnZhXc-ac1dvk2kTI_Hm8deEm68OOc6Fv0EdoNVm-mA5ACm3ORfy9Mju8g1AK9kERFpo_pLhaIGSCiQrEe0Cg02G1EzI4dbMUxsjHDTEFkeeocqfYEJ8&__tn__=%2CO%2CP-R) и [здесь](https://t.me/chgknews/1573).

*[К оглавлению](#chgk_contents)*

---

**XXVII чемпионат Украины по спортивному «Что? Где? Когда?»** прошёл 27–28 сентября 2025 года в онлайне. Вопросы задавались на украинском языке. <a id="chgk_2025"></a>

Победитель: **[«Минус один» (Киев)](https://rating.chgk.info/teams/316)**
- Владимир Островский
- Евгений Спектор
- Антон Саввин
- Александр Мудрый
- Кирилл Михайлов
- Владимир Шевчук

Второе место заняла команда [senes](https://rating.chgk.info/teams/85771) (Киев), третье — [«Смажені цвяхи»](https://rating.chgk.info/teams/27522) (Киев).

Полные результаты можно найти [в этой гуглтаблице](https://docs.google.com/spreadsheets/d/1Qcht6JL0mbzF7QyNT5BTcM_9alPasXWK3hIjn71grhM/edit?gid=583114730#gid=583114730). Больше информации о турнире — [в этом телеграм-канале](https://t.me/LigaUK/831) и [здесь](https://t.me/chgknews/1253).

*[К оглавлению](#chgk_contents)*

---

**XXVI чемпионат Украины по спортивному «Что? Где? Когда?»** прошёл 4–5 декабря 2021 года в Киеве. <a id="chgk_2022"></a>

Победитель: **[«Номер 6» (Донецк)](https://rating.chgk.info/teams/308)**
- Алексей Чирков
- Павел Муха
- Эдуард Голуб
- Виктория Маландина
- Мария Докучаева
- Михаил Осадчий

Второе место разделили команды [«Приматы»](https://rating.chgk.info/teams/26956) (Днепр) и [«Минус один»](https://rating.chgk.info/teams/316) (Киев). В сезоне 2021/2022 удалось провести только первый этап. Его результаты в августе 2022 года были признаны итогами всего чемпионата

Полные результаты можно найти [в этой гуглтаблице](https://docs.google.com/spreadsheets/d/13EiLBHZgttOm8rGm1xMGetezcV_x-v9z691KpjaAh3k/edit?gid=583114730#gid=583114730). Фотографии с турнира можно посмотреть по [этой ссылке](https://www.facebook.com/events/979057086285582?post_id=1017113002479990&view=permalink). Больше информации о турнире — [на сайте чемпионата](https://docs.google.com/spreadsheets/d/13EiLBHZgttOm8rGm1xMGetezcV_x-v9z691KpjaAh3k/edit?gid=1271955621#gid=1271955621), [в этом телеграм-канале](https://t.me/LigaUK/358), [в Facebook](https://www.facebook.com/events/979057086285582) и [здесь](https://t.me/chgknews/353).

*[К оглавлению](#chgk_contents)*

---

**XXV чемпионат Украины по спортивному «Что? Где? Когда?»** проходил в два этапа. Первый этап проходил 8–9 декабря 2018 года в Харькове, второй этап — 13–14 апреля 2019 года в Киеве. <a id="chgk_2019"></a>

Победитель: **[«Минус один» (Киев)](https://rating.chgk.info/teams/316)**
- Владимир Островский
- Евгений Спектор
- Антон Саввин
- Александр Мудрый
- Ольга Дубинская
- Константин Науменко

Второе место заняла команда [Keisecker](https://rating.chgk.info/teams/27448) (Киев), третье — [«Номер 6»](https://rating.chgk.info/teams/308) (Донецк).

Полные результаты можно найти [в этой гуглтаблице](https://docs.google.com/spreadsheets/d/1AFoaaUcMyFaw0CmFsbYS1J042otAczLCpnxb099QeUo/edit?gid=1299839863#gid=1299839863).

Результаты первого этапа можно найти [на турнирном сайте](https://rating.chgk.info/tournament/5344). Фотографии с турнира можно посмотреть по [этой ссылке](https://www.facebook.com/groups/1571471789754881/posts/2273463126222407/?__cft__[0]=AZgp9M64mZ5qY9p1h9MifY3zXwBAzqKJNi5shaPCYswSXCYmDiydI8aq4bM7hDS1BHN_xnwbq37yVamrNUmlJjObeKGA9wDPslLZYQnx410WnV0B4YFOhEQdn8NNEo7-kVc_u9L5RsigPG_M-QlF_3aXNZ56-l1iE3P6D4fyNL7hhKamAHv3iawGAQu7k90WqeymUHIkzdSoKxlI4TEtGidzlKBmK2xvzbY20oZnlQjXKX-6Kzc0DmtU6tDbkgwlobI&__tn__=%2CO%2CP-R). Больше информации о турнире — [в Facebook](https://www.facebook.com/events/1053568614816442/). Результаты второго этапа можно найти [в этой гуглтаблице](https://docs.google.com/spreadsheets/d/1iY4-xG9QSnLPVHob3PMUjuhu--nQBfadKMRsDdKgE1w/edit?fbclid=IwY2xjawUkeEdleHRuA2FlbQIxMQBwZG9mAWJyaWQRMU5Iam1yd1B1UjZSU05YQ2xzcnRjBmFwcF9pZBAyMjIwMzkxNzg4MjAwODkyAAEeeLBFDP5ac3s6k_ZMheKN5LlQlxmWoENHYKAR3I8z-ThGQSNDh2gj7VS3Ihw_aem_wHYVM8e1FIJR1X_IIYY0fQ&gid=970420865#gid=970420865). Больше информации о турнире — [на сайте чемпионата](https://docs.google.com/spreadsheets/d/1cjnLTWZhfBV1HgSmfF7vPF9feXSceO3OCYNScD1_tTg/edit?fbclid=IwY2xjawUkfIxleHRuA2FlbQIxMABwZG9mAWJyaWQRMU5Iam1yd1B1UjZSU05YQ2xzcnRjBmFwcF9pZBAyMjIwMzkxNzg4MjAwODkyAAEejA1wUFq8YX2oV_QjxAHq9dCFRnuh60rgaaT15xsy13-AWHfP1NVxC1KltI0_aem_w6b-UaHHBW38wJY8lsjURg&gid=614694312#gid=614694312), [в Facebook](https://www.facebook.com/events/351499475437794) и [здесь](https://www.facebook.com/LUCshchdkofficial/posts/pfbid034DHBXNTpEa3VnKxTEJoyPFVmTQWm8oCvpa9u5PSvy6dEi6FPkeYWuqExwJSTZdDhl?__cft__[0]=AZgPXLAChJMzKKNYXP1Wa4kfxushItsnN4K-SF47XVZDYHgALWVGOl9SXKVSMI60bqRQ3wvvf9c6gx_ndCTKmCGaHYKRq5bw8WXAaSetn21JK5NweWptDJRukZY69XNZLko9GYbraTUAVXFUrtEFeYYU_w&__tn__=%2CO%2CP-R).

*[К оглавлению](#chgk_contents)*

---

**XXIV чемпионат Украины по спортивному «Что? Где? Когда?»** проходил в два этапа. Первый этап проходил 2–3 декабря 2017 года в Днепре, второй этап — 21–22 апреля 2018 года в Николаеве. <a id="chgk_2018"></a>

Победитель: **[Keisecker (Киев)](https://rating.chgk.info/teams/27448)**
- Александр Демяненко
- Олег Беседин
- Ксения Кучерова
- Антон Мартыненко
- Богдан Шевченко
- Дмитрий Стрильчук
- Ася Жаглевская-Баранова

Второе место заняла команда [«Приматы»](https://rating.chgk.info/teams/26956) (Днепр), третье — [«Номер 6»](https://rating.chgk.info/teams/308) (Донецк).

Полные результаты можно найти [на этой странице](https://luk.org.ua/tournaments/177/vysshaja-i-pervaja-ligi-chempionata-ukrainy-po-chto-gde-kogda-2-i-etap/rezultaty-vseh-etapov).

Результаты первого этапа можно найти [на этой странице](https://luk.org.ua/tournaments/162/vysshaja-i-pervaja-ligi-chempionata-ukrainy-po-chto-gde-kogda-1-i-etap/rezultatyi). Больше информации о турнире — [на сайте чемпионата](https://luk.org.ua/tournaments/162/vysshaja-i-pervaja-ligi-chempionata-ukrainy-po-chto-gde-kogda-1-i-etap). Результаты второго этапа можно найти [на турнирном сайте](https://rating.chgk.info/tournament/4931). Фотографии с турнира можно посмотреть по [этой ссылке](https://www.facebook.com/media/set/?set=oa.2087193978182657&type=3). Больше информации о турнире — [на сайте чемпионата](https://luk.org.ua/tournaments/177/vysshaja-i-pervaja-ligi-chempionata-ukrainy-po-chto-gde-kogda-2-i-etap).

*[К оглавлению](#chgk_contents)*

---

**XXIII чемпионат Украины по спортивному «Что? Где? Когда?»** проходил в два этапа. Первый этап проходил 11–12 декабря 2016 года в Ровно, второй этап — 8–9 апреля 2017 года в Харькове. <a id="chgk_2017"></a>

Победитель: **[«Минус один» (Киев)](https://rating.chgk.info/teams/316)**
- Владимир Островский
- Евгений Спектор
- Антон Саввин
- Ольга Дубинская
- Константин Науменко
- Антон Еганов

Второе место заняла команда [Keisecker](https://rating.chgk.info/teams/27448) (Киев), третье — [«Приматы»](https://rating.chgk.info/teams/26956) (Днепр).

Полные результаты можно найти [на этой странице](https://luk.org.ua/tournaments/146/vysshaja-i-pervaja-ligi-chempionata-ukrainy-po-chto-gde-kogda-2-i-etap/rezultaty-vseh-etapov).

Результаты первого этапа можно найти [на турнирном сайте](https://rating.chgk.info/tournament/4075). Фотографии с турнира можно посмотреть по [этой ссылке](https://www.facebook.com/media/set/?set=oa.1846370732264984&type=3). Больше информации о турнире — [на сайте чемпионата](https://luk.org.ua/tournaments/137/vysshaja-i-pervaja-ligi-chempionata-ukrainy-po-chto-gde-kogda-1-i-etap). Результаты второго этапа можно найти [на этой странице](https://luk.org.ua/tournaments/146/vysshaja-i-pervaja-ligi-chempionata-ukrainy-po-chto-gde-kogda-2-i-etap/rezultatyi). Больше информации о турнире — [на сайте чемпионата](https://luk.org.ua/tournaments/146/vysshaja-i-pervaja-ligi-chempionata-ukrainy-po-chto-gde-kogda-2-i-etap).

*[К оглавлению](#chgk_contents)*

---

**XV чемпионат Украины по спортивному «Что? Где? Когда?»** проходил в два этапа. Первый этап проходил 29–30 ноября 2008 года в Харькове, второй этап — 14–15 февраля 2009 года в Одессе. <a id="chgk_2009"></a>

Победитель: **[«Приматы» (Днепр)](https://rating.chgk.info/teams/26956)**
- Евгений Шляхов
- Алексей Филановский
- Инна Пискун
- Дмитрий Пискун
- Мария Крыленко
- Павел Гербер
- Юлия Виноградова

Второе место заняла команда [«ХИИТ - 2000»](https://rating.chgk.info/teams/2205) (Харьков), третье — [«Мінус один»](https://rating.chgk.info/teams/316) (Киев).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/435).

Вопросы турнира можно почитать [здесь](https://gotquestions.online/pack/4308). Больше информации о турнире — [здесь](http://letopis.chgk.info/200811Kharkov-res.html) и [в Летописи](http://letopis.chgk.info/200811Kharkov.html). Вопросы турнира можно почитать [здесь](https://gotquestions.online/pack/4307). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200902Odessa.html).

*[К оглавлению](#chgk_contents)*

---

**XIV чемпионат Украины по спортивному «Что? Где? Когда?»** проходил в два этапа. Первый этап проходил 1–2 декабря 2007 года, второй этап — 23–24 февраля 2008 года в Одессе. <a id="chgk_2008"></a>

Победитель: **[«От Винта - Братья по фазе» (Харьков)](https://rating.chgk.info/teams/210)**
- Игорь Флору
- Ольга Неумывакина
- Виталий Маруда
- Максим Евланов
- Вадим Данько
- Дмитрий Башук

Второе место заняла команда [«ОНУ им. Мечникова»](https://rating.chgk.info/teams/200) (Одесса), третье — [«26958»](https://rating.chgk.info/teams/26958) (Днепр).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/312).

Вопросы турнира можно почитать [здесь](https://gotquestions.online/pack/4307). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200802Odessa.html).

*[К оглавлению](#chgk_contents)*

---

**XIII чемпионат Украины по спортивному «Что? Где? Когда?»** проходил в два этапа. Первый этап проходил 9–10 декабря 2006 года в Алчевске, второй этап — 24 марта 2007 года в Одессе. <a id="chgk_2007"></a>

Победитель: **[«ХИИТ — 2000» (Харьков)](https://rating.chgk.info/teams/2205)**
- Владимир Улахович
- Андрей Стаханов
- Анна Орлова
- Константин Колесник
- Дарья Колесник
- Павел Ерёмин
- Евгений Духопельников
- Алексей Баженов

Второе место заняла команда [«ОНУ им. Мечникова»](https://rating.chgk.info/teams/200) (Одесса), третье — [«Бандерлоги»](https://rating.chgk.info/teams/26958) (Запорожье).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/223). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200703Odessa.html).

Вопросы турнира можно почитать [здесь](http://gotquestions.online/pack/4512). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200703Odessa.html). Вопросы турнира можно почитать [здесь](https://gotquestions.online/pack/4673). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200703Odessa.html).

*[К оглавлению](#chgk_contents)*

---

**XII чемпионат Украины по спортивному «Что? Где? Когда?»** проходил в два этапа. Первый этап проходил 10–11 декабря 2005 года в Алчевске, второй этап — 8–9 апреля 2006 года. <a id="chgk_2006"></a>

Победитель: **[«ОНУ им. Мечникова» (Одесса)](https://rating.chgk.info/teams/200)**
- Александр Шатух
- Леонид Черненко
- Андрей Цвигун
- Вячеслав Санников
- Владислав Пристинский
- Константин Оверченко
- Алексей Баев

Второе место заняла [«Команда Евгении Канищевой»](https://rating.chgk.info/teams/230) (Симферополь), третье — [«Сливки — Форс-Мажор»](https://rating.chgk.info/teams/26955) (Харьков).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/167). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200512LUK.html).

Результаты первого этапа можно найти [на этой странице](http://letopis.chgk.info/200512LUK-1res.html). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200512LUK-1res.html). Результаты второго этапа можно найти [на этой странице](http://letopis.chgk.info/200512LUK-2res.html). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200512LUK-2res.html).

*[К оглавлению](#chgk_contents)*

---

**XI чемпионат Украины по спортивному «Что? Где? Когда?»** проходил в два этапа. Первый этап проходил 27–28 ноября 2004 года в Харькове, второй этап — 19–20 февраля 2005 года в Одессе. <a id="chgk_2005"></a>

Победитель: **[«Команда Евгении Канищевой» (Симферополь)](https://rating.chgk.info/teams/230)**
- Ян Шапиро
- Ирина Морозовская
- Татьяна Луговская
- Евгения Канищева
- Ольга Новикова
- Павел Гольдин
- Анатолий Вассерман

Второе место заняла команда [«От Винта — Братья по фазе»](https://rating.chgk.info/teams/210) (Харьков), третье — [«Гамбринус»](https://rating.chgk.info/teams/192) (Одесса).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/73). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200411LUK.html).

Результаты первого этапа можно найти [на этой странице](http://letopis.chgk.info/200411LUK-1official.html). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200411LUK-1official.html). Результаты второго этапа можно найти [на этой странице](http://letopis.chgk.info/200411LUK-2res.html). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200411LUK-2res.html).

*[К оглавлению](#chgk_contents)*

---

**X чемпионат Украины по спортивному «Что? Где? Когда?»** проходил в три этапа. Первый этап проходил 15 ноября 2003 года, второй этап — 17 января 2004 года, третий этап — 13 марта 2004 года в Симферополе. <a id="chgk_2004"></a>

Победитель: **[«Команда Евгении Канищевой» (Симферополь)](https://rating.chgk.info/teams/230)**

*Состав [«Команда Евгении Канищевой»](https://rating.chgk.info/teams/230) (Симферополь) неизвестен. Если вы что-то о нём знаете, напишите, пожалуйста, на <chgknews.info@gmail.com>.*

Второе место заняла команда [«Гамбринус»](https://rating.chgk.info/teams/192) (Одесса), третье — [«ХИИТ — 2000»](https://rating.chgk.info/teams/2205) (Харьков). Чемпионат проводился на вопросах команд. Подробнее о его схеме читайте [в Летописи](http://letopis.chgk.info/200311Ukraine-invit.html).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournaments/20).

Результаты первого этапа можно найти [на этой странице](http://letopis.chgk.info/200311Ukraine-1scores.html). Результаты второго этапа можно найти [на этой странице](http://letopis.chgk.info/200311Ukraine-2scores.html). Результаты третьего этапа можно найти [на этой странице](http://letopis.chgk.info/200311Ukraine-3scores.html).

*[К оглавлению](#chgk_contents)*

---

**IX чемпионат Украины по спортивному «Что? Где? Когда?»** прошёл 18–19 октября 2002 года в Ровно. <a id="chgk_2002"></a>

Победитель: **[«От Винта — Братья по фазе» (Харьков)](https://rating.chgk.info/teams/210)**

*Состав команды [«От Винта — Братья по фазе»](https://rating.chgk.info/teams/210) (Харьков) неизвестен. Если вы что-то о нём знаете, напишите, пожалуйста, на <chgknews.info@gmail.com>.*

Второе место заняла команда [«ОНУ им. Мечникова»](https://rating.chgk.info/teams/200) (Одесса), третье — [«Команда Евгении Канищевой»](https://rating.chgk.info/teams/230) (Симферополь).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/1316).

*[К оглавлению](#chgk_contents)*

---

**VIII чемпионат Украины по спортивному «Что? Где? Когда?»** прошёл 25–27 октября 2001 года в Ялте. <a id="chgk_2001"></a>

Победитель: **[«От Винта — Братья по фазе» (Харьков)](https://rating.chgk.info/teams/210)**
- Лариса Ольховская
- Ольга Неумывакина
- Виталий Маруда
- Максим Евланов
- Вадим Данько
- Дмитрий Башук

Второе место заняла [«Команда Мороховского»](https://rating.chgk.info/teams/28673) (Одесса), третье — [«ОНУ им. Мечникова»](https://rating.chgk.info/teams/200) (Одесса).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/1192).

*[К оглавлению](#chgk_contents)*

---

**VIII Открытый чемпионат Украины по спортивному ЧГК** прошёл 5–7 октября 2000 года в Харькове. <a id="chgk_2000"></a>

Победитель: **[«Команда Мороховского» (Одесса)](https://rating.chgk.info/teams/28673)**
- Борис Бурда
- Татьяна Богатырёва
- Роман Морозовский
- Ирина Морозовская
- Татьяна Луговская
- Анатолий Вассерман

Второе место заняла команда [«Стирол»](https://rating.chgk.info/teams/540) (Горловка), третье — [«Порт Южный»](https://rating.chgk.info/teams/29247) (Одесса).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/1044).

*[К оглавлению](#chgk_contents)*

---

**VI чемпионат Украины по спортивному «Что? Где? Когда?»** прошёл 9–11 сентября 1999 года в Виннице. <a id="chgk_1999"></a>

Победитель: **[«Стирол» (Горловка)](https://rating.chgk.info/teams/540)**
- Илья Сименко
- Александр Кондарев
- Владислав Пристинский
- Борис Левин
- Игорь Кузьмин
- Николай Жовнер

Второе место заняла [«Команда Мороховского»](https://rating.chgk.info/teams/28673) (Одесса), третье — [«Порт Южный»](https://rating.chgk.info/teams/29247) (Одесса).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/1062), вопросы турнира можно почитать [здесь](https://gotquestions.online/pack/3838).

*[К оглавлению](#chgk_contents)*

---

**V чемпионат Украины по спортивному «Что? Где? Когда?»** прошёл 10–13 сентября 1998 года в Ворзеле. <a id="chgk_1998"></a>

Победитель: **[«Футбол» (Киев)](https://rating.chgk.info/teams/29830)**

*Состав команды [«Футбол»](https://rating.chgk.info/teams/29830) (Киев) неизвестен. Если вы что-то о нём знаете, напишите, пожалуйста, на <chgknews.info@gmail.com>.*

Второе место заняла команда [«Судоходство»](https://rating.chgk.info/teams/200) (Одесса), третье — [«Команда Данько»](https://rating.chgk.info/teams/210) (Харьков). Первое и второе места определились по рейтингу вопросов.

Вопросы турнира можно почитать [здесь](https://gotquestions.online/pack/4001). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/199809Kiev.html).

*[К оглавлению](#chgk_contents)*

---

**IV чемпионат Украины по спортивному «Что? Где? Когда?»** прошёл 20 сентября 1997 года в Днепропетровске. <a id="chgk_1997"></a>

Победитель: **[«Стирол» (Горловка)](https://rating.chgk.info/teams/540)**

*Состав команды [«Стирол»](https://rating.chgk.info/teams/540) (Горловка) неизвестен. Если вы что-то о нём знаете, напишите, пожалуйста, на <chgknews.info@gmail.com>.*

Второе место заняла команда [«От Винта»](https://rating.chgk.info/teams/45704) (Харьков), третье — [«Команда Мороховского»](https://rating.chgk.info/teams/28673) (Одесса).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/1576), вопросы турнира можно почитать [здесь](https://gotquestions.online/pack/4071).

*[К оглавлению](#chgk_contents)*

---

**III чемпионат Украины по спортивному «Что? Где? Когда?»** прошёл 12–14 сентября 1996 года в Днепропетровске. <a id="chgk_1996"></a>

Победитель: **[«Стирол» (Горловка)](https://rating.chgk.info/teams/540)**

*Состав команды [«Стирол»](https://rating.chgk.info/teams/540) (Горловка) неизвестен. Если вы что-то о нём знаете, напишите, пожалуйста, на <chgknews.info@gmail.com>.*

Второе место заняла [«Команда Мороховского»](https://rating.chgk.info/teams/28673) (Одесса), третье — [«Порт Южный»](https://rating.chgk.info/teams/29247) (Одесса).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/1552).

*[К оглавлению](#chgk_contents)*

---

**II чемпионат Украины по спортивному «Что? Где? Когда?»** прошёл в январе 1995 года в Днепропетровске. <a id="chgk_1995"></a>

Победитель: **[«Команда Мороховского» (Одесса)](https://rating.chgk.info/teams/28673)**

*Состав [«Команда Мороховского»](https://rating.chgk.info/teams/28673) (Одесса) неизвестен. Если вы что-то о нём знаете, напишите, пожалуйста, на <chgknews.info@gmail.com>.*
 Больше информации о турнире — [в Летописи](http://letopis.chgk.info/199501Dnepropetrovsk.html).

*[К оглавлению](#chgk_contents)*

---

<div class="country-tab-end"></div>
<div class="country-tab-start" data-tab="game-brain"></div>

<a id="game-brain"></a><a id="brain_contents" name="brain_contents"></a>

- [X чемпионат Украины по БР (2008)](#brain_2008)
- [IX чемпионат Украины по БР (2007)](#brain_2007)
- [VIII чемпионат Украины по БР (2006)](#brain_2006)
- [VII чемпионат Украины по БР (2005)](#brain_2005)
- [VI чемпионат Украины по БР (2004)](#brain_2004)
- [V чемпионат Украины по БР (2003)](#brain_2003)
- [IV чемпионат Украины по БР (2002)](#brain_2002)
- [III чемпионат Украины по БР (2001)](#brain_2001)
- [II чемпионат Украины по БР (2000)](#brain_2000)
- [I чемпионат Украины по БР (1999)](#brain_1999)


**X чемпионат Украины по брейн-рингу** прошёл 18–20 апреля 2008 года в Кировограде. <a id="brain_2008"></a>

Победитель: **[«Первая столица» (Харьков)](https://rating.chgk.info/teams/1472)**

*Состав команды [«Первая столица»](https://rating.chgk.info/teams/1472) (Харьков) неизвестен. Если вы что-то о нём знаете, напишите, пожалуйста, на <chgknews.info@gmail.com>.*

Второе место заняла команда [«Мания величия»](https://rating.chgk.info/teams/204) (Запорожье), третье — «Асгард — МДГУ» (Николаев).

Вопросы турнира можно почитать [здесь](https://gotquestions.online/pack/4195). Больше информации о турнире — [здесь](http://letopis.chgk.info/200804Kirovograd-official.html) и [в Летописи](http://letopis.chgk.info/200804Kirovograd.html).

*[К оглавлению](#brain_contents)*

---

**IX чемпионат Украины по брейн-рингу** прошёл 22–24 апреля 2007 года в Сумах. <a id="brain_2007"></a>

Победитель: **[«От Винта — Братья по фазе» (Харьков)](https://rating.chgk.info/teams/210)**
- Игорь Флору
- Вадим Данько
- Ольга Неумывакина
- Максим Евланов
- Дмитрий Башук

Второе место заняла команда [«Тёмная лошадка — Золотая амфора»](https://rating.chgk.info/teams/383) (Киев), третье — [Yellow'ая Subмарина](https://rating.chgk.info/teams/1606) (Донецк).

Вопросы турнира можно почитать [здесь](https://gotquestions.online/pack/4272). Больше информации о турнире — [здесь](http://letopis.chgk.info/200704Sumy-res.html) и [в Летописи](http://letopis.chgk.info/200704Sumy.html).

*[К оглавлению](#brain_contents)*

---

**VIII чемпионат Украины по брейн-рингу** прошёл 21–22 апреля 2006 года в Днепропетровске. <a id="brain_2006"></a>

Победитель: **[«От Винта — Братья по фазе» (Харьков)](https://rating.chgk.info/teams/210)**

*Состав команды [«От Винта — Братья по фазе»](https://rating.chgk.info/teams/210) (Харьков) неизвестен. Если вы что-то о нём знаете, напишите, пожалуйста, на <chgknews.info@gmail.com>.*

Второе место заняла команда [StarSoft — Приматы](https://rating.chgk.info/teams/26956) (Днепропетровск), третье — [«От Винта — Композит»](https://rating.chgk.info/teams/483) (Харьков).

Полные результаты можно найти [на этой странице](http://letopis.chgk.info/200604UkrBrain-official.html), вопросы турнира можно почитать [здесь](https://gotquestions.online/pack/4293). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200604UkrBrain.html).

*[К оглавлению](#brain_contents)*

---

**VII чемпионат Украины по брейн-рингу** прошёл 8–10 апреля 2005 года в Харькове. <a id="brain_2005"></a>

Победитель: **[«Сливки — Форс-Мажор» (Харьков)](https://rating.chgk.info/teams/26955)**
- Антон Ходоренко
- Александр Фомин
- Алексей Сильвестров
- Дмитрий Кукленко
- Елена Кочемировская
- Владислав Карнацевич
- Ольга Зайденварг
- Сергей Зубков

Второе место заняла команда [«Тёмная лошадка — Золотая амфора»](https://rating.chgk.info/teams/383) (Киев), третье — [«От Винта — Братья по фазе»](https://rating.chgk.info/teams/210) (Харьков).

Полные результаты можно найти [на этой странице](http://letopis.chgk.info/200504Kharkov-res.html), вопросы турнира можно почитать [здесь](https://gotquestions.online/pack/4285). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200504Kharkov.html).

*[К оглавлению](#brain_contents)*

---

**VI чемпионат Украины по брейн-рингу** прошёл 9–11 апреля 2004 года в Харькове. <a id="brain_2004"></a>

Победитель: **[«От Винта — Братья по фазе» (Харьков)](https://rating.chgk.info/teams/210)**
- Ольга Неумывакина
- Максим Евланов
- Вадим Данько
- Дмитрий Башук
- Виталий Маруда
- Лариса Ольховская
- Игорь Флору

Второе место заняла команда [«Объектив»](https://rating.chgk.info/teams/761) (Харьков), третье — [От Винта — Zodiak](https://rating.chgk.info/teams/1470) (Харьков).

Полные результаты можно найти [на этой странице](http://letopis.chgk.info/200404UkrBrain-res.html). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200404UkrBrain.html).

*[К оглавлению](#brain_contents)*

---

**V чемпионат Украины по брейн-рингу** прошёл 11–13 апреля 2003 года в Харькове. <a id="brain_2003"></a>

Победитель: **[«Сливки» (Харьков)](https://rating.chgk.info/teams/29640)**
- Евгений Духопельников
- Евгения Духопельникова
- Елена Кочемировская
- Сергей Зубков
- Александр Фомин

Второе место заняла команда [«Клинков — Золотая амфора»](https://rating.chgk.info/teams/383) (Киев), третье — [«Объектив»](https://rating.chgk.info/teams/761) (Харьков).

Полные результаты можно найти [на этой странице](http://letopis.chgk.info/200304Kharkov-results.html). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200304Kharkov.html).

*[К оглавлению](#brain_contents)*

---

**IV чемпионат Украины по брейн-рингу** прошёл 15–17 февраля 2002 года в Харькове. <a id="brain_2002"></a>

Победитель: **[«Проект Геркулес» (Новоукраинка)](https://rating.chgk.info/teams/26969)**

*Состав команды [«Проект Геркулес»](https://rating.chgk.info/teams/26969) (Новоукраинка) неизвестен. Если вы что-то о нём знаете, напишите, пожалуйста, на <chgknews.info@gmail.com>.*

Второе место заняла команда [«От Винта — Братья по фазе»](https://rating.chgk.info/teams/210) (Харьков), третье — [«Приматы»](https://rating.chgk.info/teams/26956) (Днепропетровск). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200202UkrBrain.html).

*[К оглавлению](#brain_contents)*

---

**III чемпионат Украины по брейн-рингу** прошёл 6–8 апреля 2001 года в Одессе. <a id="brain_2001"></a>

Победитель: **[«ОНУ им. Мечникова» (Одесса)](https://rating.chgk.info/teams/200)**

*Состав команды [«ОНУ им. Мечникова»](https://rating.chgk.info/teams/200) (Одесса) неизвестен. Если вы что-то о нём знаете, напишите, пожалуйста, на <chgknews.info@gmail.com>.*

Второе место заняла команда [«Стирол»](https://rating.chgk.info/teams/540) (Горловка), третье — [«Торпедный отсек»](https://rating.chgk.info/teams/267) (Донецк).

Полные результаты можно найти [на этой странице](http://letopis.chgk.info/200104OdessaBrain-official.html). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200104OdessaBrain.html).

*[К оглавлению](#brain_contents)*

---

**II чемпионат Украины по брейн-рингу** прошёл 7–9 апреля 2000 года в Харькове. <a id="brain_2000"></a>

Победитель: **[«От Винта — Братья по фазе» (Харьков)](https://rating.chgk.info/teams/210)**

*Состав команды [«От Винта — Братья по фазе»](https://rating.chgk.info/teams/210) (Харьков) неизвестен. Если вы что-то о нём знаете, напишите, пожалуйста, на <chgknews.info@gmail.com>.*

Второе место заняла команда [«Барвикс»](https://rating.chgk.info/teams/255) (Днепропетровск), третье — [«Стирол»](https://rating.chgk.info/teams/540) (Горловка).

Полные результаты можно найти [на этой странице](http://letopis.chgk.info/200004Kharkov-scores.html). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200004Kharkov.html).

*[К оглавлению](#brain_contents)*

---

**I чемпионат Украины по брейн-рингу** прошёл 14–16 мая 1999 года в Харькове. <a id="brain_1999"></a>

Победитель: **[«ОК» (Харьков)](https://rating.chgk.info/teams/202)**

*Состав команды [«ОК»](https://rating.chgk.info/teams/202) (Харьков) неизвестен. Если вы что-то о нём знаете, напишите, пожалуйста, на <chgknews.info@gmail.com>.*

Второе место заняла команда [«Сливки»](https://rating.chgk.info/teams/29640) (Харьков), третье — [«ОГУ»](https://rating.chgk.info/teams/200) (Одесса). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/199905Kharkov.html).

*[К оглавлению](#brain_contents)*

---

<div class="country-tab-end"></div>
<div class="country-tab-start" data-tab="game-ek"></div>

<a id="game-ek"></a><a id="ek_contents" name="ek_contents"></a>

- [VII чемпионат Украины по ЭК (2009)](#ek_2009)
- [VI чемпионат Украины по ЭК (2008)](#ek_2008)
- [V чемпионат Украины по ЭК (2007)](#ek_2007)
- [IV чемпионат Украины по ЭК (2006)](#ek_2006)
- [III чемпионат Украины по ЭК (2005)](#ek_2005)
- [II чемпионат Украины по ЭК (2004)](#ek_2004)
- [I чемпионат Украины по ЭК (2003)](#ek_2003)
- [Экспериментальный чемпионат Украины по эрудит-квартету (2002)](#ek_2002)


**VII чемпионат Украины по эрудит-квартету** прошёл 30 октября–1 ноября 2009 года. Город проведения пока неизвестен. <a id="ek_2009"></a>

Победитель: **[«От Винта — Братья по фазе» (Харьков)](https://rating.chgk.info/teams/210)**
- Вадим Данько
- Дмитрий Башук
- Ольга Неумывакина
- Максим Евланов

Второе место заняла команда [«Феникс»](https://rating.chgk.info/teams/1955) (Одесса), третье — «Имени Тео Уолкотта» (Киев).

Полные результаты можно найти [на этой странице](http://letopis.chgk.info/200910UkraineJeop-tablesEQ.html). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200910UkraineJeop.html).

*[К оглавлению](#ek_contents)*

---

**VI чемпионат Украины по эрудит-квартету** прошёл 31 октября–2 ноября 2008 года в Харькове. <a id="ek_2008"></a>

Победитель: **[«От Винта — Братья по фазе» (Харьков)](https://rating.chgk.info/teams/210)**
- Вадим Данько
- Дмитрий Башук
- Ольга Неумывакина
- Максим Евланов

Второе место заняла команда [«Южный Парк»](https://rating.chgk.info/teams/4777) (Одесса), третье — «Мегабобры» (Киев).

Полные результаты можно найти [на этой странице](http://letopis.chgk.info/200810KharkovJeop-resEQ.html). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200810KharkovJeop.html).

*[К оглавлению](#ek_contents)*

---

**V чемпионат Украины по эрудит-квартету** прошёл 5–7 октября 2007 года в Одессе. <a id="ek_2007"></a>

Победитель: **[«Феникс» (Одесса)](https://rating.chgk.info/teams/1955)**
- Анатолий Вассерман
- Роман Козелов
- Татьяна Аудерская
- Елена Каминская

Второе место заняла команда «Мегабобры» (Киев), третье — «302-бис» (Днепропетровск). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200710Odessa.html).

*[К оглавлению](#ek_contents)*

---

**IV чемпионат Украины по эрудит-квартету** прошёл 22–24 сентября 2006 года в Харькове. <a id="ek_2006"></a>

Победитель: **[«Стирол» (Горловка)](https://rating.chgk.info/teams/540)**
- Владислав Пристинский
- Борис Левин
- Денис Михалёв
- Вадим Мирошниченко

Второе место заняла команда [«От Винта — Братья по фазе»](https://rating.chgk.info/teams/210) (Харьков), третье — [«А-Капелла»](https://rating.chgk.info/teams/4199) (Николаев).

Полные результаты можно найти [на этой странице](http://letopis.chgk.info/200609Kharkov-resEQ.html). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200609Kharkov.html).

*[К оглавлению](#ek_contents)*

---

**III чемпионат Украины по эрудит-квартету** прошёл 22–24 июля 2005 года в Харькове. <a id="ek_2005"></a>

Победитель: **[«От Винта — Братья по фазе» (Харьков)](https://rating.chgk.info/teams/210)**
- Вадим Данько
- Дмитрий Башук
- Ольга Неумывакина
- Максим Евланов

Второе место заняла команда «Коминферн» (Кременчуг), третье — [«Стирол»](https://rating.chgk.info/teams/540) (Горловка).

Полные результаты можно найти [на этой странице](http://letopis.chgk.info/200507Kharkov-scores.html). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200507Kharkov.html).

*[К оглавлению](#ek_contents)*

---

**II чемпионат Украины по эрудит-квартету** прошёл 13–15 августа 2004 года в Харькове. <a id="ek_2004"></a>

Победитель: **[«Стирол» (Горловка)](https://rating.chgk.info/teams/540)**
- Борис Левин
- Денис Михалёв
- Владислав Пристинский
- Денис Попов

Второе место заняла команда «БСЭ» (Днепропетровск), третье — [P.S.](https://rating.chgk.info/teams/1075) (Днепропетровск).

Полные результаты можно найти [на этой странице](http://letopis.chgk.info/200405UkrJeop-tablesQ.html). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200405UkrJeop.html).

*[К оглавлению](#ek_contents)*

---

**I чемпионат Украины по эрудит-квартету** прошёл 1–3 августа 2003 года в Харькове. <a id="ek_2003"></a>

Победитель: **[«Минус один» (Киев)](https://rating.chgk.info/teams/316)**
- Александр Елисаветский
- Владимир Печерога
- Алексей Филановский
- Дмитрий Гиленко

Второе место заняла команда [«Стирол»](https://rating.chgk.info/teams/540) (Горловка), третье — [«От Винта — Братья по фазе»](https://rating.chgk.info/teams/210) (Харьков).

Полные результаты можно найти [на этой странице](http://letopis.chgk.info/200308Kharkov-QuartScores.html). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200308Kharkov.html).

*[К оглавлению](#ek_contents)*

---

**Экспериментальный чемпионат Украины по эрудит-квартету** прошёл 17–19 мая 2002 года в Киеве. <a id="ek_2002"></a>

Победитель: **[«От Винта — Братья по фазе» (Харьков)](https://rating.chgk.info/teams/210)**
- Вадим Данько
- Дмитрий Башук
- Ольга Неумывакина
- Максим Евланов

Второе место заняла команда «Одесса» (Одесса), третье — [«Стирол»](https://rating.chgk.info/teams/540) (Горловка).

Полные результаты можно найти [на этой странице](http://letopis.chgk.info/200205KharkovJeop-results.html), вопросы турнира можно почитать [здесь](https://gotquestions.online/pack/3843). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200205KharkovJeop.html).

*[К оглавлению](#ek_contents)*

---

<div class="country-tab-end"></div>
<div class="country-tab-start" data-tab="game-ssi"></div>

<a id="game-ssi"></a><a id="ssi_contents" name="ssi_contents"></a>

- [XXI чемпионат Украины по ССИ (2026, на украинском языке)](#ssi_2026)
- [XX чемпионат Украины по ССИ (2025, на украинском языке)](#ssi_2025)
- [XIX чемпионат Украины по ССИ (2024, на украинском языке)](#ssi_2024)
- [XVIII чемпионат Украины по ССИ (2021)](#ssi_2021)
- [XVII чемпионат Украины по ССИ (2019)](#ssi_2019)
- [XVI чемпионат Украины по ССИ (2018)](#ssi_2018)
- [XV чемпионат Украины по ССИ (2017, на украинском языке)](#ssi_2017)
- [XIV чемпионат Украины по ССИ (2016)](#ssi_2016)
- [XIII чемпионат Украины по ССИ (2015)](#ssi_2015)
- [XII чемпионат Украины по ССИ (2014)](#ssi_2014)
- [XI чемпионат Украины по ССИ (2013)](#ssi_2013)
- [X чемпионат Украины по ССИ (2012)](#ssi_2012)
- [IX чемпионат Украины по ССИ (2011)](#ssi_2011)
- [VIII чемпионат Украины по ССИ (2010)](#ssi_2010)
- [VII чемпионат Украины по ССИ (2009)](#ssi_2009)
- [VI чемпионат Украины по ССИ (2008)](#ssi_2008)
- [V чемпионат Украины по ССИ (2008)](#ssi_2008)
- [IV чемпионат Украины по ССИ (2006)](#ssi_2006)
- [III чемпионат Украины по ССИ (2005)](#ssi_2005)
- [II чемпионат Украины по ССИ (2004)](#ssi_2004)
- [I чемпионат Украины по ССИ (2003)](#ssi_2003)
- [Экспериментальный чемпионат Украины по спортивной «Своей игре» (2002)](#ssi_2002)


**XXI чемпионат Украины по спортивной «Своей игре»** прошёл 7 мая–16 июня 2026 года в онлайне. Вопросы задавались на украинском языке. <a id="ssi_2026"></a>

Победитель: **[Антон Мартыненко](https://rating.chgk.info/player/19990)**

Второе место занял [Евгений Гурт](https://rating.chgk.info/player/8532), третье — [Андрей Данченко](https://rating.chgk.info/player/8850).

Полные результаты можно найти [в этой гуглтаблице](https://docs.google.com/spreadsheets/d/10fwViAY_8ckXuNXn6GhzuQYt2KcSX1moNOMHepyNFg4/edit?gid=1028935314#gid=1028935314). Больше информации о турнире — [в этом телеграм-канале](https://t.me/c/2088760967/178) и [здесь](https://t.me/chgknews/1488).

Также доступно связанное с турниром видео: [финал чемпионата](https://www.youtube.com/watch?v=Q-_IrmnQNIM) (Youtube).

*[К оглавлению](#ssi_contents)*

---

**XX чемпионат Украины по спортивной «Своей игре»** прошёл 28 апреля–8 июня 2025 года в онлайне. Вопросы задавались на украинском языке. <a id="ssi_2025"></a>

Победитель: **[Алексей Чирков](https://rating.chgk.info/player/35124)**

Второе место занял [Антон Мартыненко](https://rating.chgk.info/player/19990), третье — [Игорь Цвяк](https://rating.chgk.info/player/155200).

Полные результаты можно найти [в этой гуглтаблице](https://docs.google.com/spreadsheets/d/1cubdzIkVBgsRm--ZNEVYeSZDNLFAxFdua5gEmwfDd40/edit?gid=1915504037#gid=1915504037). Больше информации о турнире — [в этом телеграм-канале](https://t.me/LigaUK/772) и [здесь](https://t.me/chgknews/1166).

Также доступно связанное с турниром видео: [финал чемпионата](https://www.youtube.com/watch?v=GY8nu87C8o4) (Youtube).

*[К оглавлению](#ssi_contents)*

---

**XIX чемпионат Украины по спортивной «Своей игре»** прошёл 6 мая–15 июня 2024 года в онлайне. Вопросы задавались на украинском языке. <a id="ssi_2024"></a>

Победитель: **[Антон Мартыненко](https://rating.chgk.info/player/19990)**

Второе место занял [Андрей Мартыненко](https://rating.chgk.info/player/19992), третье — [Алексей Чирков](https://rating.chgk.info/player/35124).

Полные результаты можно найти [в этой гуглтаблице](https://docs.google.com/spreadsheets/d/1-0CTHL8G__Z89NyMnEoWKZCXCyCc_9Pt6eJakt23fD0/edit?gid=671782412#gid=671782412). Больше информации о турнире — [в этом телеграм-канале](https://t.me/vt_luk/34) и [здесь](https://t.me/chgknews/870).

*[К оглавлению](#ssi_contents)*

---

**XVIII чемпионат Украины по спортивной «Своей игре»** прошёл 4–5 декабря 2021 года в Киеве. <a id="ssi_2021"></a>

Победитель: **[Антон Мартыненко](https://rating.chgk.info/player/19990)**

Второе место занял [Илья Новиков](https://rating.chgk.info/player/22935), третье — [Андрей Мартыненко](https://rating.chgk.info/player/19992).

Фотографии с турнира можно посмотреть по [этой ссылке](https://www.facebook.com/photo/?fbid=1902130196640897&set=a.1902122199975030).

*[К оглавлению](#ssi_contents)*

---

**XVII чемпионат Украины по спортивной «Своей игре»** прошёл 13–14 октября 2019 года в Киеве. <a id="ssi_2019"></a>

Победитель: **[Дмитрий Литвинов](https://rating.chgk.info/player/18490)**

Второе место занял [Евгений Шляхов](https://rating.chgk.info/player/36398), третье — [Тарас Вахрив](https://rating.chgk.info/player/5224). Больше информации о ходе сезона можно найти в [этой гуглтаблице](https://docs.google.com/spreadsheets/d/1tp51SAn2b6VCb8WP-BQ851i0rGCXXacvdqvqCOdqRoA/edit?gid=1083674975#gid=1083674975).

Полные результаты можно найти [в этой гуглтаблице](https://docs.google.com/spreadsheets/d/1jmOqeB3uclt4mc6wZ259Zn_eCFakcinBcMdFkRLQfPs/edit?fbclid=IwY2xjawUkcHhleHRuA2FlbQIxMABwZG9mAWJyaWQRMU5Iam1yd1B1UjZSU05YQ2xzcnRjBmFwcF9pZBAyMjIwMzkxNzg4MjAwODkyAAEeeYIZBkewccrIr9l_ZYTAo3WZQUm5MnuLDgzypNRl50DyjDatWj0Z4cx7u3w_aem_-ihH8iOYJULyE9ql5wEdag&gid=1045047531#gid=1045047531). Фотографии с турнира можно посмотреть по [этой ссылке](https://www.facebook.com/media/set?vanity=LUCshchdkofficial&set=a.1256451341208789). Больше информации о турнире — [в Facebook](https://www.facebook.com/events/673565669777449/).

*[К оглавлению](#ssi_contents)*

---

**XVI чемпионат Украины по спортивной «Своей игре»** прошёл 13–15 октября 2018 года в Киеве. <a id="ssi_2018"></a>

Победитель: **[Андрей Данченко](https://rating.chgk.info/player/8850)**

Второе место занял [Эдуард Голуб](https://rating.chgk.info/player/7420), третье — [Евгений Шляхов](https://rating.chgk.info/player/36398).

Полные результаты можно найти [на этой странице](https://luk.org.ua/tournaments/187/predvaritelnyi-etap-chempionata-ukrainy-po-chgk-chempionat-ukrainy-po-svoei-igre/rezultaty-svoei-igry).

*[К оглавлению](#ssi_contents)*

---

**XV чемпионат Украины по спортивной «Своей игре»** прошёл 14–17 октября 2017 года в Львове. Вопросы задавались на украинском языке. <a id="ssi_2017"></a>

Победитель: **[Антон Мартыненко](https://rating.chgk.info/player/19990)**

Второе место занял [Тарас Вахрив](https://rating.chgk.info/player/5224), третье — [Андрей Мартыненко](https://rating.chgk.info/player/19992). Больше информации о турнире — [здесь](https://luk.org.ua/tournaments/157/predvaritelnyi-etap-chempionata-ukrainy-po-chgk-chempionat-ukrainy-po-svoei-igre).

*[К оглавлению](#ssi_contents)*

---

**XIV чемпионат Украины по спортивной «Своей игре»** прошёл 14–16 октября 2016 года в Запорожье. <a id="ssi_2016"></a>

Победитель: **[Тарас Вахрив](https://rating.chgk.info/player/5224)**

Второе место занял [Антон Мартыненко](https://rating.chgk.info/player/19990), третье — [Евгений Шляхов](https://rating.chgk.info/player/36398). Больше информации о турнире — [на сайте чемпионата](https://luk.org.ua/tournaments/132/kubok-ukrainy-po-chto-gde-kogda-chempionat-ukrainy-po-svoei-igre).

*[К оглавлению](#ssi_contents)*

---

**XIII чемпионат Украины по спортивной «Своей игре»** прошёл 28–29 ноября 2015 года в Николаеве. <a id="ssi_2015"></a>

Победитель: **[Владимир Печерога](https://rating.chgk.info/player/24852)**

Второе место занял [Александр Камин](https://rating.chgk.info/player/37617), третье — [Александр Кудрявцев](https://rating.chgk.info/player/16799). Больше информации о турнире — [на сайте чемпионата](https://luk.org.ua/tournaments/110/chempionat-ukrainy-po-svoei-igre).

*[К оглавлению](#ssi_contents)*

---

**XII чемпионат Украины по спортивной «Своей игре»** прошёл 1–2 ноября 2014 года в Николаеве. <a id="ssi_2014"></a>

Победитель: **[Александр Кудрявцев](https://rating.chgk.info/player/16799)**

Второе место занял [Дмитрий Литвинов](https://rating.chgk.info/player/18490), третье — [Андрей Грищук](https://rating.chgk.info/player/8240). Больше информации о турнире — [на сайте чемпионата](https://luk.org.ua/tournaments/87/chempionat-ukrainy-po-svoei-igre).

*[К оглавлению](#ssi_contents)*

---

**XI чемпионат Украины по спортивной «Своей игре»** прошёл 2–3 ноября 2013 года в Запорожье. <a id="ssi_2013"></a>

Победитель: **[Владимир Печерога](https://rating.chgk.info/player/24852)**

Второе место занял [Евгений Шляхов](https://rating.chgk.info/player/36398), третье — [Александр Кудрявцев](https://rating.chgk.info/player/16799). Больше информации о турнире — [на сайте чемпионата](https://luk.org.ua/tournaments/70/chempionat-ukrainy-po-svoei-igre).

*[К оглавлению](#ssi_contents)*

---

**X чемпионат Украины по спортивной «Своей игре»** прошёл 24–25 ноября 2012 года в Запорожье. <a id="ssi_2012"></a>

Победитель: **[Анатолий Вассерман](https://rating.chgk.info/player/5195)**

Второе место занял [Владимир Печерога](https://rating.chgk.info/player/24852), третье — [Алексей Новаков](https://rating.chgk.info/player/22896).

Полные результаты можно найти [на этой странице](https://luk.org.ua/tournaments/25/chempionat-ukrainyi-po-svoey-igre/rezultatyi). Фотографии с турнира можно посмотреть по [этой ссылке](https://luk.org.ua/tournaments/25/chempionat-ukrainyi-po-svoey-igre/gallery). Больше информации о турнире — [на сайте чемпионата](https://luk.org.ua/tournaments/25/chempionat-ukrainyi-po-svoey-igre).

*[К оглавлению](#ssi_contents)*

---

**IX чемпионат Украины по спортивной «Своей игре»** прошёл 3–4 декабря 2011 года в Николаеве. <a id="ssi_2011"></a>

Победитель: **[Анатолий Вассерман](https://rating.chgk.info/player/5195)**

Второе место занял [Константин Колесник](https://rating.chgk.info/player/15096), третье — [Александр Кудрявцев](https://rating.chgk.info/player/16799). Больше информации о турнире — [на сайте чемпионата](https://luk.org.ua/tournaments/4/chempionat-ukrainyi-po-svoey-igre).

*[К оглавлению](#ssi_contents)*

---

**VIII чемпионат Украины по спортивной «Своей игре»** прошёл 10–12 декабря 2010 года в Харькове. <a id="ssi_2010"></a>

Победитель: **[Анатолий Вассерман](https://rating.chgk.info/player/5195)**

Второе место занял [Константин Колесник](https://rating.chgk.info/player/15096), третье — [Максим Евланов](https://rating.chgk.info/player/10136). Больше информации о турнире — [на сайте чемпионата](https://luk.org.ua/tournaments/64/chempionat-ukrainy-po-svoei-igre-i-erudit-kvartetu).

*[К оглавлению](#ssi_contents)*

---

**VII чемпионат Украины по спортивной «Своей игре»** прошёл 30 октября–1 ноября 2009 года. Город проведения пока неизвестен. <a id="ssi_2009"></a>

Победитель: **[Дмитрий Литвинов](https://rating.chgk.info/player/18490)**

Второе место занял [Сергей Разумов](https://rating.chgk.info/player/26574), третье — [Дмитрий Башук](https://rating.chgk.info/player/2763).

Полные результаты можно найти [на этой странице](http://letopis.chgk.info/200910UkraineJeop-tablesSI.html). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200910UkraineJeop.html).

*[К оглавлению](#ssi_contents)*

---

**VI чемпионат Украины по спортивной «Своей игре»** прошёл 31 октября–2 ноября 2008 года в Харькове. <a id="ssi_2008"></a>

Победитель: **[Вадим Данько](https://rating.chgk.info/player/8852)**

Второе место занял [Владимир Печерога](https://rating.chgk.info/player/24852), третье — [Антон Еганов](https://rating.chgk.info/player/10182).

Полные результаты можно найти [на этой странице](http://letopis.chgk.info/200810KharkovJeop-resSI.html). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200810KharkovJeop.html).

*[К оглавлению](#ssi_contents)*

---

**V чемпионат Украины по спортивной «Своей игре»** прошёл 5–7 октября 2007 года в Одессе. <a id="ssi_2008"></a>

Победитель: **[Владислав Пристинский](https://rating.chgk.info/player/26016)**

Второе место занял [Денис Кухаренко](https://rating.chgk.info/player/17557), третье — [Максим Евланов](https://rating.chgk.info/player/10136).

Полные результаты можно найти [на этой странице](http://letopis.chgk.info/200710Odessa-tablesCHUSI.html). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200710Odessa.html).

*[К оглавлению](#ssi_contents)*

---

**IV чемпионат Украины по спортивной «Своей игре»** прошёл 22–24 сентября 2006 года в Харькове. <a id="ssi_2006"></a>

Победитель: **[Анатолий Вассерман](https://rating.chgk.info/player/5195)**

Второе место занял [Александр Камин](https://rating.chgk.info/player/37617), третье — [Виктор Саранча](https://rating.chgk.info/player/28238).

Полные результаты можно найти [на этой странице](http://letopis.chgk.info/200609Kharkov-resSI.html). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200609Kharkov.html).

*[К оглавлению](#ssi_contents)*

---

**III чемпионат Украины по спортивной «Своей игре»** прошёл 22–24 июля 2005 года в Харькове. <a id="ssi_2005"></a>

Победитель: **[Анатолий Вассерман](https://rating.chgk.info/player/5195)**

Второе место занял [Юрий Вашкулат](https://rating.chgk.info/player/5246), третье — [Дмитрий Литвинов](https://rating.chgk.info/player/18490).

Полные результаты можно найти [на этой странице](http://letopis.chgk.info/200507Kharkov-scores.html). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200507Kharkov.html).

*[К оглавлению](#ssi_contents)*

---

**II чемпионат Украины по спортивной «Своей игре»** прошёл 13–15 августа 2004 года в Харькове. <a id="ssi_2004"></a>

Победитель: **[Владислав Пристинский](https://rating.chgk.info/player/26016)**

Второе место занял [Анатолий Вассерман](https://rating.chgk.info/player/5195), третье — [Константин Колесник](https://rating.chgk.info/player/15096).

Полные результаты можно найти [на этой странице](http://letopis.chgk.info/200405UkrJeop-tablesJ.html). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200405UkrJeop.html).

*[К оглавлению](#ssi_contents)*

---

**I чемпионат Украины по спортивной «Своей игре»** прошёл 1–3 августа 2003 года в Харькове. <a id="ssi_2003"></a>

Победитель: **[Владислав Пристинский](https://rating.chgk.info/player/26016)**

Второе место занял [Александр Клейн](https://rating.chgk.info/player/14347), третье — [Алексей Паевский](https://rating.chgk.info/player/23944).

Полные результаты можно найти [на этой странице](http://letopis.chgk.info/200308Kharkov-JeopScores.html). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200308Kharkov.html).

*[К оглавлению](#ssi_contents)*

---

**Экспериментальный чемпионат Украины по спортивной «Своей игре»** прошёл 17–19 мая 2002 года в Киеве. <a id="ssi_2002"></a>

Победитель: **[Владислав Пристинский](https://rating.chgk.info/player/26016)**

Второе место занял [Анатолий Вассерман](https://rating.chgk.info/player/5195), третье — [Александр Немировский](https://rating.chgk.info/player/22476).

Полные результаты можно найти [на этой странице](http://letopis.chgk.info/200205KharkovJeop-results.html), вопросы турнира можно почитать [здесь](https://gotquestions.online/pack/3843). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200205KharkovJeop.html).

*[К оглавлению](#ssi_contents)*

---

<div class="country-tab-end"></div>
<div class="country-tab-start" data-tab="missing-data"></div>

<a id="missing-data"></a>

Ниже собрана информация о том, каких данных не хватает в том или ином турнире.

<table>
<thead>
<tr><th>Год</th><th>Турнир</th><th>Чего не хватает</th></tr>
</thead>
<tbody>
<tr><td>2022</td><td>XXVI чемпионат Украины по ЧГК</td><td>неизвестны составы обладателей второго и третьего мест.</td></tr>
<tr><td>2009</td><td>VII чемпионат Украины по ССИ</td><td>неизвестно место проведения.</td></tr>
<tr><td>2009</td><td>VII чемпионат Украины по ЭК</td><td>неизвестно место проведения.</td></tr>
<tr><td>2008</td><td>XIV чемпионат Украины по ЧГК</td><td>неизвестно место проведения.</td></tr>
<tr><td>2008</td><td>X чемпионат Украины по БР</td><td>неизвестны составы победителя и обладателей второго и третьего мест.</td></tr>
<tr><td>2007</td><td>IX чемпионат Украины по БР</td><td>неизвестны составы победителя и обладателей второго и третьего мест.</td></tr>
<tr><td>2006</td><td>XII чемпионат Украины по ЧГК</td><td>неизвестно место проведения.</td></tr>
<tr><td>2006</td><td>VIII чемпионат Украины по БР</td><td>неизвестны составы победителя и обладателей второго и третьего мест.</td></tr>
<tr><td>2004</td><td>X чемпионат Украины по ЧГК</td><td>неизвестно место проведения.</td></tr>
<tr><td>2004</td><td>X чемпионат Украины по ЧГК</td><td>неизвестно место проведения.</td></tr>
<tr><td>2004</td><td><a href="https://rating.chgk.info/tournaments/20">X чемпионат Украины по ЧГК</a></td><td>неизвестны составы победителя и обладателей второго и третьего мест.</td></tr>
<tr><td>2002</td><td><a href="https://rating.chgk.info/tournament/1316">IX чемпионат Украины по ЧГК</a></td><td>неизвестны составы победителя и обладателей второго места.</td></tr>
<tr><td>2002</td><td>IV чемпионат Украины по БР</td><td>неизвестны составы победителя и обладателей второго и третьего мест.</td></tr>
<tr><td>2001</td><td><a href="https://rating.chgk.info/tournament/1192">VIII чемпионат Украины по ЧГК</a></td><td>неизвестны составы обладателей второго и третьего мест.</td></tr>
<tr><td>2001</td><td>III чемпионат Украины по БР</td><td>неизвестны составы победителя и обладателей второго и третьего мест.</td></tr>
<tr><td>2000</td><td><a href="https://rating.chgk.info/tournament/1044">VIII Открытый чемпионат Украины по спортивному ЧГК</a></td><td>неизвестен состав обладателей третьего места.</td></tr>
<tr><td>2000</td><td>II чемпионат Украины по БР</td><td>неизвестны составы победителя и обладателей второго и третьего мест.</td></tr>
<tr><td>1999</td><td><a href="https://rating.chgk.info/tournament/1062">VI чемпионат Украины по ЧГК</a></td><td>неизвестны составы обладателей второго и третьего мест.</td></tr>
<tr><td>1999</td><td>I чемпионат Украины по БР</td><td>неизвестны составы победителя и обладателей второго и третьего мест.</td></tr>
<tr><td>1998</td><td>V чемпионат Украины по ЧГК</td><td>неизвестны составы победителя и обладателей второго и третьего мест.</td></tr>
<tr><td>1997</td><td><a href="https://rating.chgk.info/tournament/1576">IV чемпионат Украины по ЧГК</a></td><td>неизвестны составы победителя и обладателей второго и третьего мест.</td></tr>
<tr><td>1996</td><td><a href="https://rating.chgk.info/tournament/1552">III чемпионат Украины по ЧГК</a></td><td>неизвестны составы победителя и обладателей второго и третьего мест.</td></tr>
<tr><td>1995</td><td>II чемпионат Украины по ЧГК</td><td>неизвестны составы победителя и обладателей второго и третьего мест, точная дата проведения турнира.</td></tr>
</tbody>
</table>

<div class="country-tab-end"></div>
<div class="country-tab-start" data-tab="sources"></div>

<a id="sources"></a>

Здесь указан список источников, откуда взята та или иная информация на этой странице.

<table>
<thead>
<tr><th>Турнир</th><th>Год</th><th>Источники</th></tr>
</thead>
<tbody>
<tr><td>XXVI чемпионат Украины по ЧГК</td><td>2021</td><td><a href="https://www.facebook.com/photo/?fbid=1902129776640939&amp;set=a.1902122199975030">фото в мероприятии чемпионата в Фейсбуке</a> (состав «Приматов»), <a href="https://www.facebook.com/photo/?fbid=1902128633307720&amp;set=a.1902122199975030">фото в мероприятии чемпионата в Фейсбуке</a> (Итыгин был в составе «Приматов»), <a href="https://www.facebook.com/photo/?fbid=1902129206640996&amp;set=a.1902122199975030">фото в мероприятии чемпионата в Фейсбуке</a> (Малиновский был в составе «Приматов»), <a href="https://www.facebook.com/photo/?fbid=1901389066715010&amp;set=a.1901397673380816">фото в мероприятии чемпионата в Фейсбуке</a> (состав «Минус один»), <a href="https://www.facebook.com/photo/?fbid=1902135033307080&amp;set=a.1902122199975030">фото в мероприятии чемпионата в Фейсбуке</a> (состав «Номер 6»)</td></tr>
<tr><td>XXV чемпионат Украины по ЧГК</td><td>2019</td><td><a href="https://www.facebook.com/groups/1571471789754881/posts/2336588419909877/?__cft__[0]=AZgVcQLnz-ExBun4cjFXYmQDbv4uM6uJbJT3qNCBZdc13nSQzdTc57-SIXD9ZYhbrDZ35_ZqAyKSnTx20kKIG7MrjlJHi4_7oB19luYefJj_I_BgV_4v586k0hAvqWNck-_94PKtQSISPL_IpRAyISRrYCQi5LvQTRauoErEUhSSK-Ryl8EUPvfiFb4l-A&amp;__tn__=%2CO%2CP-R">https://www.facebook.com/groups/1571471789754881/posts/2336588419909877/?__cft__[0]=AZgVcQLnz-ExBun4cjFXYmQDbv4uM6uJbJT3qNCBZdc13nSQzdTc57-SIXD9ZYhbrDZ35_ZqAyKSnTx20kKIG7MrjlJHi4_7oB19luYefJj_I_BgV_4v586k0hAvqWNck-_94PKtQSISPL_IpRAyISRrYCQi5LvQTRauoErEUhSSK-Ryl8EUPvfiFb4l-A&amp;__tn__=%2CO%2CP-R</a></td></tr>
<tr><td>IX чемпионат Украины по БР</td><td>2007</td><td><a href="http://letopis.chgk.info/200704Sumy-Ulakhovich.html">репортаж Владимира Улаховича</a> (состав призёров (неполный))</td></tr>
</tbody>
</table>

<div class="country-tab-end"></div>
