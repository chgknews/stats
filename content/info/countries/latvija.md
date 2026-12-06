---
title: Латвия
weight: 1
bookToC: false
---

# Латвия

Чемпионаты Латвии проводятся с 2004 года.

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
<nav class="country-tab-bar" role="tablist"><button type="button" role="tab" class="is-active" data-tab="teams" aria-selected="true">Команды</button><button type="button" role="tab" data-tab="players" aria-selected="false">Игроки</button><button type="button" role="tab" data-tab="game-chgk" aria-selected="false">Турниры по ЧГК</button><button type="button" role="tab" data-tab="game-ssi" aria-selected="false">Турниры по ССИ</button><button type="button" role="tab" data-tab="missing-data" aria-selected="false">Проблемы</button><button type="button" role="tab" data-tab="sources" aria-selected="false">Источники и благодарности</button></nav>
<div class="country-tab-hide-until-ready"></div>
<div class="country-tab-start" data-tab="teams"></div>

<a id="teams"></a>

<table>
<thead>
<tr><th>Команда</th><th>Город</th><th>I</th><th>II</th><th>III</th><th>∑</th></tr>
</thead>
<tbody>
<tr>
<td><a href="https://rating.chgk.info/teams/4032">X-promt</a></td>
<td>Рига</td>
<td>7</td>
<td>2</td>
<td>4</td>
<td>13</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/2040">Три Икса</a></td>
<td>Даугавпилс</td>
<td>5</td>
<td>0</td>
<td>0</td>
<td>5</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/5975">Total</a></td>
<td>Рига</td>
<td>3</td>
<td>1</td>
<td>3</td>
<td>7</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/3424">TGDNSKY KOHb</a></td>
<td>Рига</td>
<td>2</td>
<td>3</td>
<td>2</td>
<td>7</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/935">Глюки</a></td>
<td>Рига</td>
<td>2</td>
<td>1</td>
<td>0</td>
<td>3</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/54476">Теория чистых ожиданий</a></td>
<td>Рига</td>
<td>1</td>
<td>4</td>
<td>0</td>
<td>5</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/4789">Коммуникативные неудачи</a></td>
<td>Рига</td>
<td>1</td>
<td>1</td>
<td>3</td>
<td>5</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/4174">Центровые</a></td>
<td>Рига</td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>4</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/1765">ГДР</a></td>
<td>Даугавпилс</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/1424">Napalm</a></td>
<td>Рига</td>
<td>0</td>
<td>1</td>
<td>2</td>
<td>3</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/5521">Н.И.Ш.А.</a></td>
<td>Рига</td>
<td>0</td>
<td>1</td>
<td>2</td>
<td>3</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/6432">Зима далеко!</a></td>
<td>Даугавпилс</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>2</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/5517">Non-Sense</a></td>
<td>Рига</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/315">Proline D</a></td>
<td>Даугавпилс</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/4173">АК-47</a></td>
<td>Рига</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/104402">Вероломство образов</a></td>
<td>Рига</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/54558">Трамонтана</a></td>
<td>Рига</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/3425">Бронепоезд из Ромашково</a></td>
<td>Рига</td>
<td>0</td>
<td>0</td>
<td>2</td>
<td>2</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/3164">E=mc^2</a></td>
<td>Рига</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/5142">Жак-Ив Кустодиев</a></td>
<td>Рига</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/1425">Потому что Гладиолус!</a></td>
<td>Рига</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
</tr>
</tbody>
</table>

<div class="country-tab-end"></div>
<div class="country-tab-start" data-tab="players"></div>

<a id="players"></a>

<table>
<thead>
<tr><th rowspan="2">Игрок</th><th colspan="4" style="text-align:center">Все медали</th><th colspan="3" style="text-align:center">ЧГК</th><th colspan="3" style="text-align:center">ССИ</th></tr>
<tr><th>I</th><th>II</th><th>III</th><th>∑</th><th>I</th><th>II</th><th>III</th><th>I</th><th>II</th><th>III</th></tr>
</thead>
<tbody>
<tr>
<td><a href="https://rating.chgk.info/player/39152">Максим Крайнов</a></td>
<td>9</td>
<td>4</td>
<td>4</td>
<td>17</td>
<td>7</td>
<td>3</td>
<td>4</td>
<td>2</td>
<td>1</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/29487">Виолетта Слесаренко-Крайнова</a></td>
<td>7</td>
<td>3</td>
<td>4</td>
<td>14</td>
<td>7</td>
<td>3</td>
<td>4</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/5007">Александр Варрик</a></td>
<td>7</td>
<td>3</td>
<td>3</td>
<td>13</td>
<td>7</td>
<td>3</td>
<td>3</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/7737">Евгений Горелик</a></td>
<td>7</td>
<td>2</td>
<td>4</td>
<td>13</td>
<td>7</td>
<td>2</td>
<td>4</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/1352">Айварс Анчупанс</a></td>
<td>6</td>
<td>2</td>
<td>5</td>
<td>13</td>
<td>6</td>
<td>2</td>
<td>5</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/35718">Юрий Шатц</a></td>
<td>5</td>
<td>3</td>
<td>5</td>
<td>13</td>
<td>3</td>
<td>2</td>
<td>3</td>
<td>2</td>
<td>1</td>
<td>2</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/27436">Александр Ручковский</a></td>
<td>5</td>
<td>2</td>
<td>5</td>
<td>12</td>
<td>5</td>
<td>2</td>
<td>5</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/66403">Виталий Бреев</a></td>
<td>5</td>
<td>2</td>
<td>2</td>
<td>9</td>
<td>5</td>
<td>2</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/10473">Вадим Ермак</a></td>
<td>3</td>
<td>2</td>
<td>4</td>
<td>9</td>
<td>3</td>
<td>2</td>
<td>3</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/10474">Марина Ермак</a></td>
<td>3</td>
<td>2</td>
<td>3</td>
<td>8</td>
<td>3</td>
<td>2</td>
<td>3</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/13372">Алексей Капустин</a></td>
<td>2</td>
<td>3</td>
<td>3</td>
<td>8</td>
<td>1</td>
<td>2</td>
<td>3</td>
<td>1</td>
<td>1</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/958">Анастасия Амалина</a></td>
<td>1</td>
<td>5</td>
<td>2</td>
<td>8</td>
<td>1</td>
<td>5</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/23804">Константин Ошмян</a></td>
<td>3</td>
<td>1</td>
<td>3</td>
<td>7</td>
<td>3</td>
<td>1</td>
<td>3</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/6098">Дмитрий Воронов</a></td>
<td>2</td>
<td>2</td>
<td>2</td>
<td>6</td>
<td>2</td>
<td>2</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/23326">Дмитрий Озернов</a></td>
<td>2</td>
<td>2</td>
<td>2</td>
<td>6</td>
<td>2</td>
<td>2</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/29786">Марина Снегирёва</a></td>
<td>2</td>
<td>2</td>
<td>2</td>
<td>6</td>
<td>2</td>
<td>2</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/45151">Андрей Гусев</a></td>
<td>1</td>
<td>4</td>
<td>1</td>
<td>6</td>
<td>1</td>
<td>4</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/29578">Александр Смирнов</a></td>
<td>1</td>
<td>3</td>
<td>2</td>
<td>6</td>
<td>1</td>
<td>3</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/39879">Альберт Нургалеев</a></td>
<td>1</td>
<td>3</td>
<td>2</td>
<td>6</td>
<td>1</td>
<td>3</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/10387">Ирина Емельянова</a></td>
<td>1</td>
<td>3</td>
<td>2</td>
<td>6</td>
<td>1</td>
<td>3</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/25110">Владислав Плисс</a></td>
<td>2</td>
<td>2</td>
<td>1</td>
<td>5</td>
<td>2</td>
<td>2</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/27324">Александрс Рудницкис</a></td>
<td>2</td>
<td>1</td>
<td>2</td>
<td>5</td>
<td>2</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/66401">Дмитрий Дорожко</a></td>
<td>1</td>
<td>4</td>
<td>0</td>
<td>5</td>
<td>1</td>
<td>4</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/24684">Кирилл Петров</a></td>
<td>1</td>
<td>4</td>
<td>0</td>
<td>5</td>
<td>1</td>
<td>4</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/42700">Андрей Архипов</a></td>
<td>1</td>
<td>1</td>
<td>3</td>
<td>5</td>
<td>1</td>
<td>1</td>
<td>3</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/8808">Алексей Данилов</a></td>
<td>0</td>
<td>3</td>
<td>2</td>
<td>5</td>
<td>0</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>2</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/2466">Александр Барбакадзе</a></td>
<td>4</td>
<td>0</td>
<td>0</td>
<td>4</td>
<td>4</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/30014">Владимир Соловьёв</a></td>
<td>4</td>
<td>0</td>
<td>0</td>
<td>4</td>
<td>4</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/14849">Наталья Кожанова</a></td>
<td>4</td>
<td>0</td>
<td>0</td>
<td>4</td>
<td>4</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/27246">Наталия Руберте</a></td>
<td>3</td>
<td>1</td>
<td>0</td>
<td>4</td>
<td>3</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/23459">Ирина Нургалеева</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/34417">Борис Цилевич</a></td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>4</td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/25975">Дмитрий Пресс</a></td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>4</td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/29425">Дмитрий Скрипник</a></td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>4</td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/13345">Евгений Капитульский</a></td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>4</td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/30772">Кирилл Суровов</a></td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>4</td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/29784">Сергей Снегирёв</a></td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>4</td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/93424">Элина Ахундова</a></td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>4</td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/4582">Игорь Бурочкин</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/18490">Дмитрий Литвинов</a></td>
<td>3</td>
<td>0</td>
<td>0</td>
<td>3</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>2</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/8761">Алексей Дайнеко</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/16247">Василий Кравцев</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/83875">Владимир Горбунов</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/21807">Дмитрий Мунда</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/31682">Илона Тинтс</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/7669">Сергей Горбунов</a></td>
<td>2</td>
<td>0</td>
<td>1</td>
<td>3</td>
<td>2</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/52183">Владимир Редько</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/16703">Анастасия Крюкова</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/6076">Егор Воронин</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/17955">Ольга Лауберте</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/22057">Александр Мясников</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/62943">Артём Ничипуров</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/34683">Константин Чекушин</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/36176">Валерий Шиман</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/33138">Надежда Чернова</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/7887">Ольга Госман</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/28978">Андрей Сигнаевский</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/28579">Елена Селецкая</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/38440">Александр Кумашов</a></td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>2</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/97748">Антон Ботев</a></td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>2</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/6779">Екатерина Падерина</a></td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>2</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/162306">Наталия Крупенина</a></td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>2</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/1369">Эрика Апине</a></td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>2</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/3270">Юрий Бершидский</a></td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>2</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/32919">Булат Фаттахов</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/90464">Виктория Сярги</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/7362">Всеволод Головин</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/54537">Илана Германенко</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/24744">Александр Петровский</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/26458">Андрей Пятницкий</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/13001">Андрис Казюкевич</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/65921">Валентин Веселов</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/20271">Виктор Матросов</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/46257">Владислав Иванов</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/2065">Жан Бадин</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/2066">Эвита Бадина</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/2642">Руслан Батдалов</a></td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>2</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/16373">Анастасия Дорофеева</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/36624">Владас Шукевичус</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/11491">Всеволод Захаров</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/26494">Евгений Равдин</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/29509">Сергей Слободской</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/18416">Артём Липин</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/5209">Владимир Ватмахтер</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/87348">Денис Дмитриев</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/82389">Дмитрий Кузнецов</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/5101">Игорь Васильев</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/37103">Лидия Юрченко</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/7878">Николай Горячёв</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/350375">Оксана Кирничанская</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/36178">Оксана Шимане</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/54366">Олег Айриянц</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/69515">Олег Скрипник</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/7882">Светлана Горячёва</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/34356">Светлана Цветкова</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/3574">Сергей Богаткевич</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/5157">Татьяна Васильева</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/31619">Александр Тимофеев</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/8326">Алексей Грязных</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/34684">Алла Чекушина</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/36673">Андрей Шумаков</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/6843">Вадим Германенко</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/18508">Виктор Литинский</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/34682">Вячеслав Чекушин</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/19181">Галина Мажная</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/33506">Дмитрий Фролов</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/26477">Евгений Рабинович</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/1145">Екатерина Андрющенко</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/6759">Константин Гачечиладзе</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/23749">Максим Островский</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/8368">Михаил Губенко</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/18740">Никита Лопуха</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/1381">Ольга Апсите</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/3213">Павел Березовский</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/13088">Рената Каливод</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/27245">Сергей Руберт</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/6921">Эльвира Герасимова</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/102045">Артурс Анпилоговс</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/3085">Александр Беляев</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/26883">Александр Ржавин</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/24414">Александра Ляучук</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/9618">Алиса Доннере</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/26037">Анна Прищепа</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/21428">Вадим Молдавский</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/13937">Виталий Кейран</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/18504">Владимир Литвинский</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/811">Денис Аленин</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/28954">Дмитрий Сивицкий</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/18122">Евгений Ляучук</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/25172">Евгений Поваляев</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/8929">Елена Дебрер</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/13936">Елена Кейране</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/24509">Елизавета Перец</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/29791">Иван Снетков</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/6945">Илья Герман</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/5049">Лариса Василенко</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/27860">Максим Садовский</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/205362">Марина Соловьёва-Суровова</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/8377">Михаил Губин</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/18505">Михаил Литвинский</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/3538">Наталья Снегирёва</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/231">Николай Авдеев</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/20278">Ольга Матросова</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/22617">Райтис Нугуманов</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/26382">Рихард Пфейфле</a></td>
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
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/25150">Эдгар Плявиньш</a></td>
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
</tr>
</tbody>
</table>

<div class="country-tab-end"></div>
<div class="country-tab-start" data-tab="game-chgk"></div>

<a id="game-chgk"></a><a id="chgk_contents" name="chgk_contents"></a>

- [XXII чемпионат Латвии по спортивному ЧГК (2026)](#chgk_2026)
- [XXI чемпионат Латвии по спортивному ЧГК (2025)](#chgk_2025)
- [XX чемпионат Латвии по спортивному ЧГК (2024)](#chgk_2024)
- [XIX чемпионат Латвии по спортивному ЧГК (2023)](#chgk_2023)
- [XVIII чемпионат Латвии по спортивному ЧГК (2022)](#chgk_2022)
- [XVII чемпионат Латвии по спортивному ЧГК (2020)](#chgk_2020)
- [XVI чемпионат Латвии по спортивному ЧГК (2019)](#chgk_2019)
- [XV чемпионат Латвии по спортивному ЧГК (2018)](#chgk_2018)
- [XIV чемпионат Латвии по спортивному ЧГК (2017)](#chgk_2017)
- [XIII чемпионат Латвии по спортивному ЧГК (2016)](#chgk_2016)
- [XII чемпионат Латвии по спортивному ЧГК (2015)](#chgk_2015)
- [XI чемпионат Латвии по спортивному ЧГК (2014)](#chgk_2014)
- [X чемпионат Латвии по спортивному ЧГК (2013)](#chgk_2013)
- [IX чемпионат Латвии по спортивному ЧГК (2012)](#chgk_2012)
- [VIII чемпионат Латвии по спортивному ЧГК (2011)](#chgk_2011)
- [VII чемпионат Латвии по спортивному ЧГК (2010)](#chgk_2010)
- [VI чемпионат Латвии по спортивному ЧГК (2009)](#chgk_2009)
- [V чемпионат Латвии по спортивному ЧГК (2008)](#chgk_2008)
- [IV чемпионат Латвии по спортивному ЧГК (2007)](#chgk_2007)
- [III чемпионат Латвии по спортивному ЧГК (2006)](#chgk_2006)
- [II чемпионат Латвии по спортивному ЧГК (2005)](#chgk_2005)
- [I чемпионат Латвии по спортивному ЧГК (2004)](#chgk_2004)


**XXII чемпионат Латвии по спортивному «Что? Где? Когда?»** прошёл 25 апреля 2026 года в Риге. <a id="chgk_2026"></a>

Победитель: **[X-promt (Рига)](https://rating.chgk.info/teams/4032)**
- Виталий Бреев
- Максим Крайнов
- Виолетта Слесаренко-Крайнова
- Александр Ручковский
- Дмитрий Литвинов
- Евгений Горелик
- Александр Варрик
- Айварс Анчупанс

Второе место заняла команда [«Теория чистых ожиданий»](https://rating.chgk.info/teams/54476) (Рига), третье — [«Центровые»](https://rating.chgk.info/teams/4174) (Рига).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/13599). Больше информации о турнире — [здесь](https://t.me/chgknews/1431).

*[К оглавлению](#chgk_contents)*

---

**XXI чемпионат Латвии по спортивному «Что? Где? Когда?»** прошёл 27 апреля 2025 года в Даугавпилсе. <a id="chgk_2025"></a>

Победитель: **[«Теория чистых ожиданий» (Рига)](https://rating.chgk.info/teams/54476)**
- Дмитрий Дорожко
- Андрей Гусев
- Альберт Нургалеев
- Александр Смирнов
- Кирилл Петров
- Ирина Емельянова
- Анастасия Амалина

Второе место заняла команда [«Вероломство образов»](https://rating.chgk.info/teams/104402) (Рига), третье — [X-promt](https://rating.chgk.info/teams/4032) (Рига).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/12019), вопросы турнира можно почитать [здесь](https://gotquestions.online/pack/6464). Больше информации о турнире — [здесь](https://t.me/chgknews/1120).

*[К оглавлению](#chgk_contents)*

---

**XX чемпионат Латвии по спортивному «Что? Где? Когда?»** прошёл 20 апреля 2024 года в Риге. <a id="chgk_2024"></a>

Победитель: **[«Центровые» (Рига)](https://rating.chgk.info/teams/4174)**
- Элина Ахундова
- Владимир Редько
- Борис Цилевич
- Кирилл Суровов
- Дмитрий Скрипник
- Евгений Капитульский
- Юрий Бершидский

Второе место заняла команда [«Теория чистых ожиданий»](https://rating.chgk.info/teams/54476) (Рига), третье — [X-promt](https://rating.chgk.info/teams/4032) (Рига).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/10506). Больше информации о турнире — [здесь](https://t.me/chgknews/800).

*[К оглавлению](#chgk_contents)*

---

**XIX чемпионат Латвии по спортивному «Что? Где? Когда?»** прошёл 22 апреля 2023 года в Даугавпилсе. <a id="chgk_2023"></a>

Победитель: **[«Коммуникативные неудачи» (Рига)](https://rating.chgk.info/teams/4789)**
- Наталия Крупенина
- Антон Ботев
- Александр Кумашов
- Анастасия Крюкова
- Сергей Горбунов
- Эрика Апине

Второе место заняла команда [«Теория чистых ожиданий»](https://rating.chgk.info/teams/54476) (Рига), третье — [X-promt](https://rating.chgk.info/teams/4032) (Рига).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/9025). Больше информации о турнире — [здесь](https://t.me/chgknews/490).

*[К оглавлению](#chgk_contents)*

---

**XVIII чемпионат Латвии по спортивному «Что? Где? Когда?»** прошёл 23 апреля 2022 года в Даугавпилсе. <a id="chgk_2022"></a>

Победитель: **[X-promt (Рига)](https://rating.chgk.info/teams/4032)**
- Виталий Бреев
- Максим Крайнов
- Виолетта Слесаренко-Крайнова
- Александр Ручковский
- Евгений Горелик
- Александр Варрик

Второе место заняла команда [«Центровые»](https://rating.chgk.info/teams/4174) (Рига), третье — [«Коммуникативные неудачи»](https://rating.chgk.info/teams/4789) (Рига).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/7903), вопросы турнира можно почитать [здесь](https://gotquestions.online/pack/5253). Больше информации о турнире — [здесь](https://t.me/chgknews/283).

*[К оглавлению](#chgk_contents)*

---

**XVII чемпионат Латвии по спортивному «Что? Где? Когда?»** прошёл 10–11 октября 2020 года в Саулкрасти. <a id="chgk_2020"></a>

Победитель: **[X-promt (Рига)](https://rating.chgk.info/teams/4032)**
- Виталий Бреев
- Максим Крайнов
- Виолетта Слесаренко-Крайнова
- Александр Ручковский
- Евгений Горелик
- Александр Варрик
- Айварс Анчупанс

Второе место заняла команда [«Теория чистых ожиданий»](https://rating.chgk.info/teams/54476) (Рига), третье — [«Центровые»](https://rating.chgk.info/teams/4174) (Рига).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/6751). Больше информации о турнире — [здесь](https://t.me/chgknews/35).

*[К оглавлению](#chgk_contents)*

---

**XVI чемпионат Латвии по спортивному «Что? Где? Когда?»** прошёл 20 апреля 2019 года в Даугавпилсе. <a id="chgk_2019"></a>

Победитель: **[Total (Рига)](https://rating.chgk.info/teams/5975)**
- Юрий Шатц
- Наталия Руберте
- Константин Ошмян
- Алексей Капустин
- Марина Ермак
- Вадим Ермак

Второе место заняла команда [X-promt](https://rating.chgk.info/teams/4032) (Рига), третье — [«Зима далеко!»](https://rating.chgk.info/teams/6432) (Даугавпилс).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/5576).

*[К оглавлению](#chgk_contents)*

---

**XV чемпионат Латвии по спортивному «Что? Где? Когда?»** прошёл 22 апреля 2018 года в Даугавпилсе. <a id="chgk_2018"></a>

Победитель: **[X-promt (Рига)](https://rating.chgk.info/teams/4032)**
- Виталий Бреев
- Максим Крайнов
- Сергей Снегирёв
- Виолетта Слесаренко-Крайнова
- Александр Ручковский
- Евгений Горелик
- Александр Варрик
- Айварс Анчупанс

Второе место заняла команда [«Зима далеко!»](https://rating.chgk.info/teams/6432) (Даугавпилс), третье — [Total](https://rating.chgk.info/teams/5975) (Рига).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/4884).

*[К оглавлению](#chgk_contents)*

---

**XIV чемпионат Латвии по спортивному «Что? Где? Когда?»** прошёл 8 апреля 2017 года в Даугавпилсе. <a id="chgk_2017"></a>

Победитель: **[X-promt (Рига)](https://rating.chgk.info/teams/4032)**
- Виталий Бреев
- Максим Крайнов
- Виолетта Слесаренко-Крайнова
- Александр Ручковский
- Дмитрий Пресс
- Евгений Горелик
- Александр Варрик
- Айварс Анчупанс

Второе место заняла команда [«Трамонтана»](https://rating.chgk.info/teams/54558) (Рига), третье — [«Жак-Ив Кустодиев»](https://rating.chgk.info/teams/5142) (Рига).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/4252).

*[К оглавлению](#chgk_contents)*

---

**XIII чемпионат Латвии по спортивному «Что? Где? Когда?»** прошёл 23 апреля 2016 года в Даугавпилсе. <a id="chgk_2016"></a>

Победитель: **[X-promt (Рига)](https://rating.chgk.info/teams/4032)**
- Максим Крайнов
- Виолетта Слесаренко-Крайнова
- Евгений Горелик
- Сергей Горбунов
- Александр Варрик
- Айварс Анчупанс

Второе место заняла команда [Non-Sense](https://rating.chgk.info/teams/5517) (Рига), третье — [Total](https://rating.chgk.info/teams/5975) (Рига).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/3761).

*[К оглавлению](#chgk_contents)*

---

**XII чемпионат Латвии по спортивному «Что? Где? Когда?»** прошёл 28 марта 2015 года в Даугавпилсе. <a id="chgk_2015"></a>

Победитель: **[X-promt (Рига)](https://rating.chgk.info/teams/4032)**
- Олег Скрипник
- Максим Крайнов
- Виолетта Слесаренко-Крайнова
- Евгений Горелик
- Александр Варрик
- Айварс Анчупанс

Второе место заняла команда [TGDNSKY KOHb](https://rating.chgk.info/teams/3424) (Рига), третье — [Total](https://rating.chgk.info/teams/5975) (Рига).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/3252).

*[К оглавлению](#chgk_contents)*

---

**XI чемпионат Латвии по спортивному «Что? Где? Когда?»** прошёл 22 марта 2014 года в Даугавпилсе. <a id="chgk_2014"></a>

Победитель: **[«Три Икса» (Даугавпилс)](https://rating.chgk.info/teams/2040)**
- Владимир Горбунов
- Владимир Соловьёв
- Артём Липин
- Наталья Кожанова
- Игорь Бурочкин
- Александр Барбакадзе

Второе место заняла команда [X-promt](https://rating.chgk.info/teams/4032) (Рига). Третье место разделили команды [TGDNSKY KOHb](https://rating.chgk.info/teams/3424) (Рига) и [«Н.И.Ш.А.»](https://rating.chgk.info/teams/5521) (Рига).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/2844).

*[К оглавлению](#chgk_contents)*

---

**X чемпионат Латвии по спортивному «Что? Где? Когда?»** прошёл 19 апреля 2013 года в Даугавпилсе. <a id="chgk_2013"></a>

Победитель: **[«Три Икса» (Даугавпилс)](https://rating.chgk.info/teams/2040)**
- Денис Дмитриев
- Владимир Горбунов
- Дмитрий Кузнецов
- Владимир Соловьёв
- Наталья Кожанова
- Екатерина Падерина
- Александр Барбакадзе

Второе место заняла команда [Total](https://rating.chgk.info/teams/5975) (Рига). Третье место разделили команды [X-promt](https://rating.chgk.info/teams/4032) (Рига) и [«Коммуникативные неудачи»](https://rating.chgk.info/teams/4789) (Рига).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/2360).

*[К оглавлению](#chgk_contents)*

---

**IX чемпионат Латвии по спортивному «Что? Где? Когда?»** прошёл 28 апреля 2012 года в Даугавпилсе. <a id="chgk_2012"></a>

Победитель: **[Total (Рига)](https://rating.chgk.info/teams/5975)**
- Андрей Архипов
- Юрий Шатц
- Наталия Руберте
- Константин Ошмян
- Марина Ермак
- Вадим Ермак

Второе место заняла команда [«Н.И.Ш.А.»](https://rating.chgk.info/teams/5521) (Рига), третье — [TGDNSKY KOHb](https://rating.chgk.info/teams/3424) (Рига).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/2097).

*[К оглавлению](#chgk_contents)*

---

**VIII чемпионат Латвии по спортивному «Что? Где? Когда?»** прошёл 30 апреля 2011 года в Даугавпилсе. <a id="chgk_2011"></a>

Победитель: **[«Три Икса» (Даугавпилс)](https://rating.chgk.info/teams/2040)**
- Олег Айриянц
- Оксана Шимане
- Валерий Шиман
- Владимир Соловьёв
- Наталья Кожанова
- Игорь Бурочкин
- Александр Барбакадзе

Второе место заняла команда [TGDNSKY KOHb](https://rating.chgk.info/teams/3424) (Рига), третье — [«Н.И.Ш.А.»](https://rating.chgk.info/teams/5521) (Рига).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/1798).

*[К оглавлению](#chgk_contents)*

---

**VII чемпионат Латвии по спортивному «Что? Где? Когда?»** прошёл 19 марта 2010 года в Даугавпилсе. <a id="chgk_2010"></a>

Победитель: **[«Глюки» (Рига)](https://rating.chgk.info/teams/935)**
- Илона Тинтс
- Андрей Сигнаевский
- Ирина Нургалеева
- Дмитрий Мунда
- Василий Кравцев
- Алексей Дайнеко

Второе место заняла команда [«АК-47»](https://rating.chgk.info/teams/4173) (Рига), третье — [«Коммуникативные неудачи»](https://rating.chgk.info/teams/4789) (Рига).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/605).

*[К оглавлению](#chgk_contents)*

---

**VI чемпионат Латвии по спортивному «Что? Где? Когда?»** прошёл 27 марта 2009 года в Даугавпилсе. <a id="chgk_2009"></a>

Первое место разделили команды [TGDNSKY KOHb](https://rating.chgk.info/teams/3424) (Рига) и [Total](https://rating.chgk.info/teams/5975) (Рига). Состав команды [TGDNSKY KOHb](https://rating.chgk.info/teams/3424):
- Надежда Чернова
- Марина Снегирёва
- Александрс Рудницкис
- Владислав Плисс
- Дмитрий Озернов
- Ольга Госман
- Дмитрий Воронов

Состав команды [Total](https://rating.chgk.info/teams/5975):
- Юрий Шатц
- Светлана Цветкова
- Наталия Руберте
- Константин Ошмян
- Марина Ермак
- Вадим Ермак

Третье место заняла команда [Napalm](https://rating.chgk.info/teams/1424) (Рига).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/443).

*[К оглавлению](#chgk_contents)*

---

**V чемпионат Латвии по спортивному «Что? Где? Когда?»** прошёл 22 марта 2008 года в Даугавпилсе. <a id="chgk_2008"></a>

Победитель: **[TGDNSKY KOHb (Рига)](https://rating.chgk.info/teams/3424)**
- Надежда Чернова
- Марина Снегирёва
- Александрс Рудницкис
- Владислав Плисс
- Дмитрий Озернов
- Ольга Госман
- Дмитрий Воронов

Второе место заняла команда [«Глюки»](https://rating.chgk.info/teams/935) (Рига), третье — [E=mc^2](https://rating.chgk.info/teams/3164) (Рига).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/321).

*[К оглавлению](#chgk_contents)*

---

**IV чемпионат Латвии по спортивному «Что? Где? Когда?»** прошёл 23 марта 2007 года в Даугавпилсе. <a id="chgk_2007"></a>

Победитель: **[«Глюки» (Рига)](https://rating.chgk.info/teams/935)**
- Илона Тинтс
- Елена Селецкая
- Ирина Нургалеева
- Дмитрий Мунда
- Василий Кравцев
- Алексей Дайнеко

Второе место заняла команда [«Коммуникативные неудачи»](https://rating.chgk.info/teams/4789) (Рига), третье — [Napalm](https://rating.chgk.info/teams/1424) (Рига).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/231).

*[К оглавлению](#chgk_contents)*

---

**III чемпионат Латвии по спортивному «Что? Где? Когда?»** прошёл 24 марта 2006 года в Даугавпилсе. <a id="chgk_2006"></a>

Победитель: **[«ГДР» (Даугавпилс)](https://rating.chgk.info/teams/1765)**
- Лидия Юрченко
- Светлана Горячёва
- Николай Горячёв
- Владимир Ватмахтер
- Татьяна Васильева
- Игорь Васильев
- Сергей Богаткевич

Второе место заняла команда [Proline D](https://rating.chgk.info/teams/315) (Даугавпилс), третье — [«Бронепоезд из Ромашково»](https://rating.chgk.info/teams/3425) (Рига).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/173), вопросы турнира можно почитать [здесь](https://gotquestions.online/pack/4364).

*[К оглавлению](#chgk_contents)*

---

**II чемпионат Латвии по спортивному «Что? Где? Когда?»** прошёл 25 марта 2005 года в Даугавпилсе. <a id="chgk_2005"></a>

Победитель: **[«Три Икса» (Даугавпилс)](https://rating.chgk.info/teams/2040)**

*Состав команды [«Три Икса»](https://rating.chgk.info/teams/2040) (Даугавпилс) неизвестен. Если вы что-то о нём знаете, напишите, пожалуйста, на <chgknews.info@gmail.com>.*

Второе место заняла команда [TGDNSKY KOHb](https://rating.chgk.info/teams/3424) (Рига), третье — [«Бронепоезд из Ромашково»](https://rating.chgk.info/teams/3425) (Рига).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/87), вопросы турнира можно почитать [здесь](https://gotquestions.online/pack/4324).

*[К оглавлению](#chgk_contents)*

---

**I чемпионат Латвии по спортивному «Что? Где? Когда?»** прошёл 26 марта 2004 года в Даугавпилсе. <a id="chgk_2004"></a>

Победитель: **[«Три Икса» (Даугавпилс)](https://rating.chgk.info/teams/2040)**
- Александр Барбакадзе
- Владимир Соловьёв
- Наталья Кожанова
- Игорь Бурочкин
- Оксана Кирничанская
- Валерий Шиман

Второе место заняла команда [Napalm](https://rating.chgk.info/teams/1424) (Рига), третье — [«Потому что Гладиолус!»](https://rating.chgk.info/teams/1425) (Рига).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/35). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200403Daugavpils.html).

*[К оглавлению](#chgk_contents)*

---

<div class="country-tab-end"></div>
<div class="country-tab-start" data-tab="game-ssi"></div>

<a id="game-ssi"></a><a id="ssi_contents" name="ssi_contents"></a>

- [VIII чемпионат Латвии по ССИ (2026)](#ssi_2026)
- [VII чемпионат Латвии по ССИ (2025)](#ssi_2025)
- [VI чемпионат Латвии по ССИ (2019)](#ssi_2019)
- [V чемпионат Латвии по ССИ (2018)](#ssi_2018)
- [IV чемпионат Латвии по ССИ (2017)](#ssi_2017)
- [III чемпионат Латвии по ССИ (2016)](#ssi_2016)
- [II чемпионат Латвии по ССИ (2015)](#ssi_2015)
- [I чемпионат Латвии по ССИ (2014)](#ssi_2014)


**VIII чемпионат Латвии по спортивной «Своей игре»** пройдёт 6 декабря 2026 года в Риге. <a id="ssi_2026"></a>

Победитель: **[Дмитрий Литвинов](https://rating.chgk.info/player/18490)**

Второе место занял [Артурс Анпилоговс](https://rating.chgk.info/player/102045), третье — [Виталий Бреев](https://rating.chgk.info/player/66403).

Полные результаты можно найти [в этой гуглтаблице](https://docs.google.com/spreadsheets/d/1oBtO96-F3VyvXtzBPbRyFtyJN6rYpyEBJ5mc4ts7UBE/edit?gid=792670260#gid=792670260). Фотографии с турнира можно посмотреть по [этой ссылке](https://t.me/intellect_riga/1653?comment=8022).

Больше информации о турнире — [в анонсе](https://t.me/intellect_riga/1637) и [в этом телеграм-канале](https://t.me/intellect_riga/1653).

*[К оглавлению](#ssi_contents)*

---

**VII чемпионат Латвии по спортивной «Своей игре»** прошёл 30 ноября 2025 года в Риге. <a id="ssi_2025"></a>

Победитель: **[Дмитрий Литвинов](https://rating.chgk.info/player/18490)**

Второе место занял [Максим Крайнов](https://rating.chgk.info/player/39152), третье — [Юрий Шатц](https://rating.chgk.info/player/35718).

Полные результаты можно найти [в этой гуглтаблице](https://docs.google.com/spreadsheets/d/1QoeeTdjlrpVGTd5TdaA2ZS_WhlJWuGH6lPtEL7jeNgc/edit?gid=792670260#gid=792670260). Больше информации о турнире — [здесь](https://t.me/chgknews/1322).

*[К оглавлению](#ssi_contents)*

---

**VI чемпионат Латвии по спортивной «Своей игре»** прошёл 11 мая 2019 года в Риге. <a id="ssi_2019"></a>

Победитель: **[Максим Крайнов](https://rating.chgk.info/player/39152)**

Второе место занял [Юрий Шатц](https://rating.chgk.info/player/35718), третье — [Александрс Рудницкис](https://rating.chgk.info/player/27324).

Фотографии с турнира можно посмотреть по [этой ссылке](https://www.facebook.com/boriss.cilevics/posts/pfbid02YzNtRvgdP4Y7c4QLgU39guUyrJh7Q322E3CVoQXziCLfeQjP3APt3jiveUBvsJ4kl). Больше информации о турнире — [в Facebook](https://www.facebook.com/events/814815472227624).

*[К оглавлению](#ssi_contents)*

---

**V чемпионат Латвии по спортивной «Своей игре»** прошёл 28 апреля 2018 года в Риге. <a id="ssi_2018"></a>

Победитель: **[Максим Крайнов](https://rating.chgk.info/player/39152)**

Второе место занял [Алексей Капустин](https://rating.chgk.info/player/13372), третье — [Руслан Батдалов](https://rating.chgk.info/player/2642).

*[К оглавлению](#ssi_contents)*

---

**IV чемпионат Латвии по спортивной «Своей игре»** прошёл 23 апреля 2017 года в Риге. <a id="ssi_2017"></a>

Победитель: **[Юрий Шатц](https://rating.chgk.info/player/35718)**

Второе место занял [Александрс Рудницкис](https://rating.chgk.info/player/27324), третье — [Андрей Гусев](https://rating.chgk.info/player/45151).

Фотографии с турнира можно посмотреть по [этой ссылке](https://www.facebook.com/events/1836225363298297?post_id=1839340156320151&view=permalink). Больше информации о турнире — [в Facebook](https://www.facebook.com/events/1836225363298297/).

*[К оглавлению](#ssi_contents)*

---

**III чемпионат Латвии по спортивной «Своей игре»** прошёл 16 апреля 2016 года в Риге. 

Результаты пока не учтены в статистике. <a id="ssi_2016"></a>

*[К оглавлению](#ssi_contents)*

---

**II чемпионат Латвии по спортивной «Своей игре»** прошёл 14 марта 2015 года в Риге. <a id="ssi_2015"></a>

Победитель: **[Алексей Капустин](https://rating.chgk.info/player/13372)**

Второе место занял [Алексей Данилов](https://rating.chgk.info/player/8808), третье — [Юрий Шатц](https://rating.chgk.info/player/35718).

Фотографии с турнира можно посмотреть по [этой ссылке](https://www.facebook.com/boriss.cilevics/posts/pfbid02SSevRFUFSJonjeFjo4s3rUPUePHWkCSMbX4Txa6wRPKkDwZVxXV6HtxRTXkYi3Jdl).

*[К оглавлению](#ssi_contents)*

---

**I чемпионат Латвии по спортивной «Своей игре»** прошёл 23 марта 2014 года в Даугавпилсе. <a id="ssi_2014"></a>

Победитель: **[Юрий Шатц](https://rating.chgk.info/player/35718)**

Второе место занял [Алексей Данилов](https://rating.chgk.info/player/8808), третье — [Вадим Ермак](https://rating.chgk.info/player/10473).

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
<tr><td>2016</td><td>III чемпионат Латвии по ССИ</td><td>неизвестны победитель и обладатели второго и третьего мест.</td></tr>
<tr><td>2005</td><td><a href="https://rating.chgk.info/tournament/87">II чемпионат Латвии по ЧГК</a></td><td>неизвестны составы победителя и обладателей второго и третьего мест.</td></tr>
<tr><td>2004</td><td><a href="https://rating.chgk.info/tournament/35">I чемпионат Латвии по ЧГК</a></td><td>неизвестны составы победителя и обладателей второго и третьего мест.</td></tr>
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
<tr><td>VI чемпионат Латвии по ССИ</td><td>2019</td><td><a href="https://www.znatoki.lv/forum/viewtopic.php?t=2641">Сообщение с форума рижского клуба</a> (даты чемпионата), <a href="https://www.facebook.com/boriss.cilevics/posts/pfbid02YzNtRvgdP4Y7c4QLgU39guUyrJh7Q322E3CVoQXziCLfeQjP3APt3jiveUBvsJ4kl">пост в Фейсбуке Бориса Цилевича</a> (призёры чемпионата и фотографии)</td></tr>
<tr><td>V чемпионат Латвии по ССИ</td><td>2018</td><td><a href="https://www.znatoki.lv/forum/viewtopic.php?p=37569#p37569">Сообщение с форума рижского клуба</a> (тройка призёров)</td></tr>
<tr><td>IV чемпионат Латвии по ССИ</td><td>2017</td><td><a href="https://www.znatoki.lv/forum/viewtopic.php?t=1891">Сообщение с форума рижского клуба</a> (даты чемпионата)</td></tr>
<tr><td>III чемпионат Латвии по ССИ</td><td>2016</td><td><a href="https://www.znatoki.lv/forum/viewtopic.php?t=1505">Сообщение с форума рижского клуба</a> (даты чемпионата)</td></tr>
<tr><td>I чемпионат Латвии по ССИ</td><td>2014</td><td><a href="https://www.znatoki.lv/forum/viewtopic.php?p=9299#p9299">Сообщение с форума рижского клуба</a> (призёры чемпионата)</td></tr>
<tr><td>VI чемпионат Латвии по ЧГК</td><td>2009</td><td><a href="https://www.znatoki.lv/portal/statistics/statistics-chl/statistics-chl-2009/">сайт рижского клуба</a> (делёж 1–2 мест)</td></tr>
</tbody>
</table>

<div class="country-tab-end"></div>
