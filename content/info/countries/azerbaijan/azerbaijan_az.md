---
title: На азербайджанском
weight: 1
bookToC: false
---

# Азербайджан (азербайджаноязычные турниры)

Статистика по чемпионатам страны на азербайджанском языке ещё собирается. Если у вас есть информация о ней, напишите, пожалуйста, по адресу <chgknews.info@gmail.com>.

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
<nav class="country-tab-bar" role="tablist"><button type="button" role="tab" class="is-active" data-tab="teams" aria-selected="true">Команды</button><button type="button" role="tab" data-tab="players" aria-selected="false">Игроки</button><button type="button" role="tab" data-tab="game-chgk" aria-selected="false">Чемпионаты</button><button type="button" role="tab" data-tab="missing-data" aria-selected="false">Проблемы</button><button type="button" role="tab" data-tab="sources" aria-selected="false">Источники и благодарности</button></nav>
<div class="country-tab-hide-until-ready"></div>
<div class="country-tab-start" data-tab="teams"></div>

<a id="teams"></a>

<table>
<thead>
<tr><th>Команда</th><th>Город</th><th>I</th><th>II</th><th>III</th><th>∑</th></tr>
</thead>
<tbody>
<tr>
<td><a href="https://rating.chgk.info/teams/8379">Дипломат</a></td>
<td>Баку</td>
<td>3</td>
<td>0</td>
<td>1</td>
<td>4</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/6515">Vendetta</a></td>
<td>Баку</td>
<td>2</td>
<td>4</td>
<td>1</td>
<td>7</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/100369">JM</a></td>
<td>Баку</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>2</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/299">Команда Гусейнова</a></td>
<td>Баку</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>2</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/41998">Авангард</a></td>
<td>Баку</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/65136">Revolver</a></td>
<td>Баку</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>2</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/28531">Land of Fire</a></td>
<td>Баку</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/6075">Слон в удаве</a></td>
<td>Баку</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/45190">Berserk</a></td>
<td>Баку</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td>New folder (1)</td>
<td>Баку</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/100367">Prestij</a></td>
<td>Баку</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/teams/487">Огуз</a></td>
<td>Баку</td>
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
<tr><th>Игрок</th><th>I</th><th>II</th><th>III</th><th>∑</th></tr>
</thead>
<tbody>
<tr>
<td><a href="https://rating.chgk.info/player/89873">Ашраф Пашабейли</a></td>
<td>3</td>
<td>1</td>
<td>0</td>
<td>4</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/48671">Тогрул Гурбанов</a></td>
<td>3</td>
<td>1</td>
<td>0</td>
<td>4</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/2054">Джавид Бадалбейли</a></td>
<td>3</td>
<td>0</td>
<td>0</td>
<td>3</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/8606">Русиф Гусейнов</a></td>
<td>3</td>
<td>0</td>
<td>0</td>
<td>3</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/20760">Ульви Мехралиев</a></td>
<td>2</td>
<td>2</td>
<td>1</td>
<td>5</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/27998">Джамиль Салманов</a></td>
<td>2</td>
<td>2</td>
<td>0</td>
<td>4</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/83509">Эльшан Гулиев</a></td>
<td>2</td>
<td>1</td>
<td>0</td>
<td>3</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/1871">Аббас Ахундов</a></td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>2</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/21830">Мурад Мурадов</a></td>
<td>2</td>
<td>0</td>
<td>0</td>
<td>2</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/16">Азер Абасалиев</a></td>
<td>1</td>
<td>2</td>
<td>1</td>
<td>4</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/475">Джамиля Азизова</a></td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>2</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/323">Заур Агаев</a></td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>2</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/39926">Малик Рамазанзаде</a></td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>2</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/59">Руфат Абдулла</a></td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>2</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/31396">Сеймур Теймуров</a></td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>2</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/8610">Фаик Гусейнов</a></td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>2</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/19170">Эмиль Мадатов</a></td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>2</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/9265">Орхан Джафаров</a></td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>2</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/30830">Эльмидар Сулейманов</a></td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>2</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/86689">Алибала Дуньямалиев</a></td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/33672">Илькин Халилов</a></td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/49650">Камал Мамедов</a></td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/58646">Миргейдар Гамзаев</a></td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/310711">Нурлан Абдурахманов</a></td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/23537">Роман Оркодашвили</a></td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/310713">Садиг Юсифи</a></td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/30851">Турал Султанов</a></td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/19720">Турьян Рафаэли</a></td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/47536">Эльнур Гасымзаде</a></td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/12731">Эмиль Исмаилов</a></td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/134658">Эмиль Юсублу</a></td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/48631">Бабек Гасымзаде</a></td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>2</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/86680">Сабухи Гёюшев</a></td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>2</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/47507">Эльвин Ибрагимов</a></td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>2</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/17210">Эльшан Кулиев</a></td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>2</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/21889">Азиз Муршудли</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/311529">Али Казимов</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/22132">Анар Наджафли</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/19702">Анвар Мамедов</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/48558">Асим Джалалов</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/48584">Асим Ибрагимли</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/48634">Вюгар Мамедов</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/112460">Гейдар Гамзаев</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/83658">Джавид Мамедов</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/20959">Ибрагим Мирзоев</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/12033">Нигяр Ибрагимова</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/36115">Олег Шибаев</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/30">Орхан Аббасов</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/9242">Орхан Джалилов</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/19712">Руслан Мамедов</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/878">Фариз Аликишибеков</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/83710">Хикмет Алиев</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/311531">Шафаг Алиева</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/310702">Айхан Мамедли</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/112751">Акиф Магеррамов</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/32579">Алексей Уланов</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/302585">Гасан Аббаслы</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/19703">Джавид Мамедов</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/32886">Джахангир Фараджуллаев</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/10631">Илькин Етирмишли</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/66638">Мурад Ахундов</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/101568">Нариман Велиев</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/8604">Ниджат Гусейнов</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/305488">Рахиб Исмаилов</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/36925">Фуад Эминов</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/310703">Эльгюн Абдурахманов</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/441">Эльдар Адильзаде</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/31140">Эргюн Тагиев</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/95875">Эшгин Ибрагимов</a></td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
</tr>
</tbody>
</table>

<div class="country-tab-end"></div>
<div class="country-tab-start" data-tab="game-chgk"></div>

<a id="game-chgk"></a><a id="contents" name="contents"></a>

- [IX чемпионат Азербайджан по спортивному ЧГК (2026)](#chgk_2026)
- [VIII чемпионат Азербайджан по спортивному ЧГК (2025)](#chgk_2025)
- [VII чемпионат Азербайджан по спортивному ЧГК (2024)](#chgk_2024)
- [VI чемпионат Азербайджан по спортивному ЧГК (2017)](#chgk_2017)
- [V чемпионат Азербайджан по спортивному ЧГК (2016)](#chgk_2016)
- [IV чемпионат Азербайджан по спортивному ЧГК (2014)](#chgk_2014)
- [III чемпионат Азербайджан по спортивному ЧГК (2012)](#chgk_2012)
- [II чемпионат Азербайджан по спортивному ЧГК (2010)](#chgk_2010)
- [I чемпионат Азербайджан по спортивному ЧГК (2008)](#chgk_2008)


**IX чемпионат Азербайджан по спортивному «Что? Где? Когда?»** прошёл 13 декабря 2026 года в Баку. <a id="chgk_2026"></a>

Победитель: **[JM (Баку)](https://rating.chgk.info/teams/100369)**
- Эльнур Гасымзаде
- Садиг Юсифи
- Алибала Дуньямалиев
- Эмиль Юсублу
- Миргейдар Гамзаев
- Нурлан Абдурахманов

Второе место заняла команда [Vendetta](https://rating.chgk.info/teams/6515) (Баку), третье — New folder (1) (Баку).

Полные результаты можно найти [в этой гуглтаблице](https://docs.google.com/spreadsheets/d/1Ab9B4lCU8jjvRN7rhcDvNg4zhwqw9DyRrNiMiikxxLM/edit?gid=2045113030#gid=2045113030).

*[К оглавлению](#contents)*

---

**VIII чемпионат Азербайджан по спортивному «Что? Где? Когда?»** прошёл 14 декабря 2025 года в Баку. <a id="chgk_2025"></a>

Победитель: **[Vendetta (Баку)](https://rating.chgk.info/teams/6515)**
- Ашраф Пашабейли
- Эльшан Гулиев
- Тогрул Гурбанов
- Джамиль Салманов
- Ульви Мехралиев
- Аббас Ахундов
- Азер Абасалиев

Второе место заняла команда [JM](https://rating.chgk.info/teams/100369) (Баку), третье — [Berserk](https://rating.chgk.info/teams/45190) (Баку).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/12783), вопросы турнира можно почитать [здесь](https://3sual.az/packages/2917). Больше информации о турнире — [в Facebook](https://www.facebook.com/groups/NHN.AC) и [здесь](https://t.me/chgknews/1332).

*[К оглавлению](#contents)*

---

**VII чемпионат Азербайджан по спортивному «Что? Где? Когда?»** прошёл 29 сентября 2024 года в Баку. <a id="chgk_2024"></a>

Победитель: **[Vendetta (Баку)](https://rating.chgk.info/teams/6515)**
- Ашраф Пашабейли
- Эльшан Гулиев
- Камал Мамедов
- Тогрул Гурбанов
- Малик Рамазанзаде
- Джамиль Салманов
- Ульви Мехралиев
- Аббас Ахундов

Второе место заняла команда [Revolver](https://rating.chgk.info/teams/65136) (Баку), третье — [Prestij](https://rating.chgk.info/teams/100367) (Баку).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/11174), вопросы турнира можно почитать [здесь](https://3sual.az/packages/1727). Фотографии с турнира можно посмотреть по [этой ссылке](https://www.facebook.com/groups/NHN.AC/posts/2855842777917172). Больше информации о турнире — [в Facebook](https://www.facebook.com/share/g/zpAu88bMsr6rRokK/) и [здесь](https://t.me/chgknews/943).

*[К оглавлению](#contents)*

---

**VI чемпионат Азербайджан по спортивному «Что? Где? Когда?»** прошёл 3 декабря 2017 года в Баку. <a id="chgk_2017"></a>

Победитель: **[«Дипломат» (Баку)](https://rating.chgk.info/teams/8379)**

*Состав команды [«Дипломат»](https://rating.chgk.info/teams/8379) (Баку) неизвестен. Если вы что-то о нём знаете, напишите, пожалуйста, на <chgknews.info@gmail.com>.*

Второе место заняла команда [Vendetta](https://rating.chgk.info/teams/6515) (Баку), третье — [Revolver](https://rating.chgk.info/teams/65136) (Баку).

Вопросы турнира можно почитать [здесь](https://3sual.az/packages/44). Фотографии с турнира можно посмотреть по [этой ссылке](https://oxu.az/cemiyyet/ne-harada-ne-zaman-uzre-vi-azerbaycan-cempionati-kecirildi-foto).

*[К оглавлению](#contents)*

---

**V чемпионат Азербайджан по спортивному «Что? Где? Когда?»** прошёл 18 декабря 2016 года в Баку. <a id="chgk_2016"></a>

Победитель: **[«Авангард» (Баку)](https://rating.chgk.info/teams/41998)**
- Мурад Мурадов
- Джавид Бадалбейли
- Тогрул Гурбанов
- Орхан Джафаров
- Сеймур Теймуров
- Русиф Гусейнов
- Эмиль Исмаилов

Второе место заняла команда [Vendetta](https://rating.chgk.info/teams/6515) (Баку), третье — [«Дипломат»](https://rating.chgk.info/teams/8379) (Баку).

Вопросы турнира можно почитать [здесь](https://3sual.az/packages/34).

*[К оглавлению](#contents)*

---

**IV чемпионат Азербайджан по спортивному «Что? Где? Когда?»** прошёл 1 марта 2014 года в Баку. <a id="chgk_2014"></a>

Победитель: **[«Дипломат» (Баку)](https://rating.chgk.info/teams/8379)**
- Джавид Бадалбейли
- Русиф Гусейнов
- Мурад Мурадов
- Ашраф Пашабейли

Второе место заняла команда [Land of Fire](https://rating.chgk.info/teams/28531) (Баку), третье — [Vendetta](https://rating.chgk.info/teams/6515) (Баку). Обладатели второго и третьего мест определились по результатам перестрелки.

Вопросы турнира можно почитать [здесь](https://3sual.az/packages/27). Фотографии с турнира можно посмотреть по [этой ссылке](https://www.facebook.com/media/set/?vanity=Xazarigk&set=a.727279683979433). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/201403Baku.html).

*[К оглавлению](#contents)*

---

**III чемпионат Азербайджан по спортивному «Что? Где? Когда?»** прошёл 22 декабря 2012 года в Баку. <a id="chgk_2012"></a>

Победитель: **[«Дипломат» (Баку)](https://rating.chgk.info/teams/8379)**
- Илькин Халилов
- Турал Султанов
- Эльмидар Сулейманов
- Турьян Рафаэли
- Русиф Гусейнов
- Джавид Бадалбейли

Второе место разделили команды [«Команда Гусейнова»](https://rating.chgk.info/teams/299) (Баку) и [Vendetta](https://rating.chgk.info/teams/6515) (Баку).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/2242), вопросы турнира можно почитать [здесь](https://3sual.az/packages/22). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/201212Baku.html).

*[К оглавлению](#contents)*

---

**II чемпионат Азербайджан по спортивному «Что? Где? Когда?»** прошёл 21 мая 2010 года в Баку. <a id="chgk_2010"></a>

Победитель: **[«Команда Гусейнова» (Баку)](https://rating.chgk.info/teams/299)**
- Роман Оркодашвили
- Эмиль Мадатов
- Фаик Гусейнов
- Джамиля Азизова
- Заур Агаев
- Руфат Абдулла

Второе место заняла команда [«Слон в удаве»](https://rating.chgk.info/teams/6075) (Баку), третье — [«Огуз»](https://rating.chgk.info/teams/487) (Баку).

Полные результаты можно найти [на турнирном сайте](https://rating.chgk.info/tournament/659).

*[К оглавлению](#contents)*

---

**I чемпионат Азербайджан по спортивному «Что? Где? Когда?»** прошёл 25 октября 2008 года в Баку. 

Результаты пока не учтены в статистике. <a id="chgk_2008"></a>

Вопросы турнира можно почитать [здесь](https://3sual.az/packages/596). Больше информации о турнире — [в Летописи](http://letopis.chgk.info/200810Baku.html).

*[К оглавлению](#contents)*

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
<tr><td>2025</td><td><a href="https://rating.chgk.info/tournament/12783">VIII чемпионат Азербайджан по ЧГК</a></td><td>неизвестны составы обладателей второго и третьего мест.</td></tr>
<tr><td>2017</td><td>VI чемпионат Азербайджан по ЧГК</td><td>неизвестны составы победителя и обладателей второго и третьего мест.</td></tr>
<tr><td>2016</td><td>V чемпионат Азербайджан по ЧГК</td><td>неизвестны составы победителя и обладателей второго и третьего мест.</td></tr>
<tr><td>2014</td><td>IV чемпионат Азербайджан по ЧГК</td><td>неизвестны составы победителя и обладателей второго и третьего мест.</td></tr>
<tr><td>2012</td><td><a href="https://rating.chgk.info/tournament/2242">III чемпионат Азербайджан по ЧГК</a></td><td>неизвестен состав обладателей третьего места.</td></tr>
<tr><td>2008</td><td>I чемпионат Азербайджан по ЧГК</td><td>неизвестны составы победителя и обладателей второго и третьего мест.</td></tr>
</tbody>
</table>

<div class="country-tab-end"></div>
<div class="country-tab-start" data-tab="sources"></div>

<a id="sources"></a>

Здесь указан список источников, откуда взята та или иная информация на этой странице. Спасибо за помощь в сборе информации Орхану Джафарову и Эльману Талыбову.

<table>
<thead>
<tr><th>Турнир</th><th>Год</th><th>Источники</th></tr>
</thead>
<tbody>
<tr><td>VI чемпионат Азербайджан по ЧГК</td><td>2017</td><td><a href="https://oxu.az/cemiyyet/ne-harada-ne-zaman-uzre-vi-azerbaycan-cempionati-kecirildi-foto">Новость на сайте Oxu.Az</a> (Тройка призёров)</td></tr>
<tr><td>V чемпионат Азербайджан по ЧГК</td><td>2016</td><td><a href="https://oxu.az/cemiyyet/ne-harada-ne-zaman-uzre-v-azerbaycan-cempionati-kecirildi">Новость на сайте Oxu.Az</a> (Тройка призёров и состав победителей)</td></tr>
<tr><td>IV чемпионат Азербайджан по ЧГК</td><td>2014</td><td><a href="https://www.financetime.az/news/news-view.php?id=7567">Новость на сайте FInance.Az</a> (Тройка призёров), <a href="https://www.facebook.com/photo/?fbid=727286333978768&amp;set=a.727279683979433">фото из официального альбома</a> (состав победителей), <a href="https://www.facebook.com/photo/?fbid=727285500645518&amp;set=a.727279683979433">фото из официального альбома</a> (состав бронзовых призёров)</td></tr>
</tbody>
</table>

<div class="country-tab-end"></div>
