---
title: На узбекском
weight: 1
bookToC: false
---

# Узбекистан (узбекоязычные турниры)

На этой странице собрана информация о чемпионатах Узбекистана, проводящихся с 2022 года на узбекском языке.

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
<nav class="country-tab-bar" role="tablist"><button type="button" role="tab" class="is-active" data-tab="teams" aria-selected="true">Команды</button><button type="button" role="tab" data-tab="players" aria-selected="false">Игроки</button><button type="button" role="tab" data-tab="game-ek" aria-selected="false">Турниры по ЭК</button><button type="button" role="tab" data-tab="game-ssi" aria-selected="false">Турниры по ССИ</button><button type="button" role="tab" data-tab="game-zakovat" aria-selected="false">Турниры по «Заковату»</button><button type="button" role="tab" data-tab="missing-data" aria-selected="false">Проблемы</button></nav>
<div class="country-tab-hide-until-ready"></div>
<div class="country-tab-start" data-tab="teams"></div>

<a id="teams"></a>

<table>
<thead>
<tr><th rowspan="2">Команда</th><th rowspan="2">Город</th><th colspan="4" style="text-align:center">Все медали</th><th colspan="3" style="text-align:center">«Заковат»</th><th colspan="3" style="text-align:center">ЭК</th></tr>
<tr><th>I</th><th>II</th><th>III</th><th>∑</th><th>I</th><th>II</th><th>III</th><th>I</th><th>II</th><th>III</th></tr>
</thead>
<tbody>
<tr>
<td>Jobir Ahmedov («Команда Джобира Ахмедова»)</td>
<td>Ташкент</td>
<td>1</td>
<td>3</td>
<td>1</td>
<td>5</td>
<td>1</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>2</td>
<td>0</td>
</tr>
<tr>
<td>Benom</td>
<td>Ташкент</td>
<td>1</td>
<td>1</td>
<td>3</td>
<td>5</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>2</td>
</tr>
<tr>
<td>Espero</td>
<td>Ташкент</td>
<td>4</td>
<td>0</td>
<td>0</td>
<td>4</td>
<td>3</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td>Metaverse</td>
<td>Ташкент</td>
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
</tr>
<tr>
<td>Magnum</td>
<td>Ташкент</td>
<td>1</td>
<td>2</td>
<td>1</td>
<td>4</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>1</td>
<td>1</td>
<td>0</td>
</tr>
<tr>
<td>Ilm-u ziyo</td>
<td>Ташкент</td>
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
<td>Sodiq school</td>
<td>Ташкент</td>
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
<td>Bingo</td>
<td>Ташкент</td>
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
<td>Idrok</td>
<td>Ташкент</td>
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
<td>Maestro</td>
<td>Ташкент</td>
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
<td><a href="https://rating.chgk.info/player/199137">Умархон Шариф</a></td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>2</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/160062">Абдулазиз Султонов</a></td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>2</td>
</tr>
<tr>
<td>Навруз Худжаев</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>2</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/26661">Саидакром Расулев</a></td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td>Сардорбек Абдусодиков</td>
<td>1</td>
<td>0</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td>Авазхон Нумонов</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/236592">Азиз Ханназаров</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td>Миршод Очилов</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td><a href="https://rating.chgk.info/player/75099">Сардор Ахмедов</a></td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
</tr>
<tr>
<td>Боходир Аноров</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td>Искандар Сулаймонов</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td>Фирдавс Бозоров</td>
<td>0</td>
<td>0</td>
<td>1</td>
<td>1</td>
</tr>
</tbody>
</table>

<div class="country-tab-end"></div>
<div class="country-tab-start" data-tab="game-ek"></div>

<a id="game-ek"></a><a id="ek_contents" name="ek_contents"></a>

- [IV чемпионат Узбекистана по ЭК (2026, на узбекском языке)](#ek_2026)
- [III чемпионат Узбекистана по ЭК (2025, на узбекском языке)](#ek_2025)
- [II чемпионат Узбекистана по ЭК (2024, на узбекском языке)](#ek_2024)
- [I чемпионат Узбекистана по ЭК (2023, на узбекском языке)](#ek_2023)


**IV чемпионат Узбекистана по эрудит-квартету** прошёл 29 ноября 2026 года в Ташкенте. Вопросы задавались на узбекском языке. <a id="ek_2026"></a>

Победитель: **Espero (Ташкент)**

*Состав команды Espero (Ташкент) неизвестен. Если вы что-то о нём знаете, напишите, пожалуйста, на <chgknews.info@gmail.com>.*

Второе место заняла команда Magnum (Ташкент), третье — Benom (Ташкент).

Полные результаты можно найти [в этой гуглтаблице](https://docs.google.com/spreadsheets/d/1ryM_lI30f5up3U2FHiPrpzX4jN0F5VtrpXpOPpZQ5G0/edit?gid=849886385#gid=849886385). Больше информации о турнире — [в этом телеграм-канале](https://t.me/zakovat/21929) и [здесь](https://t.me/chgknews/1640).

*[К оглавлению](#ek_contents)*

---

**III чемпионат Узбекистана по эрудит-квартету** прошёл 16 ноября 2025 года в Ташкенте. Вопросы задавались на узбекском языке. <a id="ek_2025"></a>

Победитель: **Benom (Ташкент)**

*Состав команды Benom (Ташкент) неизвестен. Если вы что-то о нём знаете, напишите, пожалуйста, на <chgknews.info@gmail.com>.*

Второе место заняла команда Sodiq school (Ташкент), третье — Metaverse (Ташкент).

*[К оглавлению](#ek_contents)*

---

**II чемпионат Узбекистана по эрудит-квартету** прошёл 9 августа 2024 года в Ташкенте. Вопросы задавались на узбекском языке. <a id="ek_2024"></a>

Победитель: **Metaverse (Ташкент)**

*Состав команды Metaverse (Ташкент) неизвестен. Если вы что-то о нём знаете, напишите, пожалуйста, на <chgknews.info@gmail.com>.*

Второе место заняла команда Jobir Ahmedov («Команда Джобира Ахмедова») (Ташкент), третье — Benom (Ташкент).

*[К оглавлению](#ek_contents)*

---

**I чемпионат Узбекистана по эрудит-квартету** прошёл 14 января 2024 года в Ташкенте. Вопросы задавались на узбекском языке. <a id="ek_2023"></a>

Победитель: **Magnum (Ташкент)**

*Состав команды Magnum (Ташкент) неизвестен. Если вы что-то о нём знаете, напишите, пожалуйста, на <chgknews.info@gmail.com>.*

Второе место заняла команда Jobir Ahmedov («Команда Джобира Ахмедова») (Ташкент), третье — Maestro (Ташкент).

*[К оглавлению](#ek_contents)*

---

<div class="country-tab-end"></div>
<div class="country-tab-start" data-tab="game-ssi"></div>

<a id="game-ssi"></a><a id="ssi_contents" name="ssi_contents"></a>

- [V чемпионат Узбекистана по ССИ (2026, на узбекском языке)](#ssi_2026)
- [IV чемпионат Узбекистана по ССИ (2025, на узбекском языке)](#ssi_2025)
- [III чемпионат Узбекистана по ССИ (2024, на узбекском языке)](#ssi_2024)
- [II чемпионат Узбекистана по ССИ (2023, на узбекском языке)](#ssi_2023)
- [I чемпионат Узбекистана по ССИ (2022, на узбекском языке)](#ssi_2022)


**V чемпионат Узбекистана по спортивной «Своей игре»** прошёл 28 ноября 2026 года в Ташкенте. Вопросы задавались на узбекском языке. <a id="ssi_2026"></a>

Победитель: **[Абдулазиз Султонов](https://rating.chgk.info/player/160062)**

Второе место занял [Сардор Ахмедов](https://rating.chgk.info/player/75099), третье — Боходир Аноров.

Полные результаты можно найти [в этой гуглтаблице](https://docs.google.com/spreadsheets/d/1htT7H1PI6LZ0GvdIUMBXsPwwvA4aURcY_GyYrGWbb_o/edit?gid=1154406653#gid=1154406653). Больше информации о турнире — [в этом телеграм-канале](https://t.me/zakovat/21922) и [здесь](https://t.me/chgknews/1640).

*[К оглавлению](#ssi_contents)*

---

**IV чемпионат Узбекистана по спортивной «Своей игре»** прошёл 15 ноября 2025 года в Ташкенте. Вопросы задавались на узбекском языке. <a id="ssi_2025"></a>

Победитель: **[Умархон Шариф](https://rating.chgk.info/player/199137)**

Второе место занял [Азиз Ханназаров](https://rating.chgk.info/player/236592), третье — Фирдавс Бозоров.

*[К оглавлению](#ssi_contents)*

---

**III чемпионат Узбекистана по спортивной «Своей игре»** прошёл 9 августа 2024 года в Ташкенте. Вопросы задавались на узбекском языке. <a id="ssi_2024"></a>

Победитель: **Сардорбек Абдусодиков**

Второе место занял [Умархон Шариф](https://rating.chgk.info/player/199137), третье — [Абдулазиз Султонов](https://rating.chgk.info/player/160062).

*[К оглавлению](#ssi_contents)*

---

**II чемпионат Узбекистана по спортивной «Своей игре»** прошёл 14 января 2024 года в Ташкенте. Вопросы задавались на узбекском языке. <a id="ssi_2023"></a>

Победитель: **Навруз Худжаев**

Второе место занял Авазхон Нумонов, третье — Искандар Сулаймонов.

*[К оглавлению](#ssi_contents)*

---

**I чемпионат Узбекистана по спортивной «Своей игре»** прошёл 25 декабря 2022 года в Ташкенте. Вопросы задавались на узбекском языке. <a id="ssi_2022"></a>

Победитель: **[Саидакром Расулев](https://rating.chgk.info/player/26661)**

Второе место занял Миршод Очилов, третье — Навруз Худжаев.

Полные результаты можно найти [на этой странице](https://t.me/zakovat/8187).

*[К оглавлению](#ssi_contents)*

---

<div class="country-tab-end"></div>
<div class="country-tab-start" data-tab="game-zakovat"></div>

<a id="game-zakovat"></a><a id="zakovat_contents" name="zakovat_contents"></a>

- [V чемпионат Узбекистана по «Заковату» (2026, на узбекском языке)](#zakovat_2026)
- [IV чемпионат Узбекистана по «Заковату» (2025, на узбекском языке)](#zakovat_2025)
- [III чемпионат Узбекистана по «Заковату» (2024, на узбекском языке)](#zakovat_2024)
- [II чемпионат Узбекистана по «Заковату» (2023, на узбекском языке)](#zakovat_2023)
- [I чемпионат Узбекистана по «Заковату» (2022, на узбекском языке)](#zakovat_2022)


**V чемпионат Узбекистана по «Заковату»** прошёл 29 ноября 2026 года в Ташкенте. Вопросы задавались на узбекском языке. <a id="zakovat_2026"></a>

Победитель: **Metaverse (Ташкент)**

*Состав команды Metaverse (Ташкент) неизвестен. Если вы что-то о нём знаете, напишите, пожалуйста, на <chgknews.info@gmail.com>.*

Второе место заняла команда Magnum (Ташкент), третье — Jobir Ahmedov («Команда Джобира Ахмедова») (Ташкент).

Полные результаты можно найти [на сайте turnirlar.uz](https://turnirlar.uz/tournament/2352#tur/1), вопросы турнира можно почитать [здесь](https://turnirlar.uz/savollar/paket/7801). Больше информации о турнире — [в этом телеграм-канале](https://t.me/zakovat/21926) и [здесь](https://t.me/chgknews/1640).

*[К оглавлению](#zakovat_contents)*

---

**IV чемпионат Узбекистана по «Заковату»** прошёл 15 ноября 2025 года в Ташкенте. Вопросы задавались на узбекском языке. <a id="zakovat_2025"></a>

Победитель: **Jobir Ahmedov («Команда Джобира Ахмедова») (Ташкент)**

*Состав команды Jobir Ahmedov («Команда Джобира Ахмедова») (Ташкент) неизвестен. Если вы что-то о нём знаете, напишите, пожалуйста, на <chgknews.info@gmail.com>.*

Второе место заняла команда Metaverse (Ташкент), третье — Magnum (Ташкент).

*[К оглавлению](#zakovat_contents)*

---

**III чемпионат Узбекистана по «Заковату»** прошёл 9 августа 2024 года в Ташкенте. Вопросы задавались на узбекском языке. <a id="zakovat_2024"></a>

Победитель: **Espero (Ташкент)**

*Состав команды Espero (Ташкент) неизвестен. Если вы что-то о нём знаете, напишите, пожалуйста, на <chgknews.info@gmail.com>.*

Второе место заняла команда Jobir Ahmedov («Команда Джобира Ахмедова») (Ташкент), третье — Idrok (Ташкент).

*[К оглавлению](#zakovat_contents)*

---

**II чемпионат Узбекистана по «Заковату»** прошёл 14 января 2024 года в Ташкенте. Вопросы задавались на узбекском языке. <a id="zakovat_2023"></a>

Победитель: **Espero (Ташкент)**

*Состав команды Espero (Ташкент) неизвестен. Если вы что-то о нём знаете, напишите, пожалуйста, на <chgknews.info@gmail.com>.*

Второе место заняла команда Ilm-u ziyo (Ташкент), третье — Benom (Ташкент).

*[К оглавлению](#zakovat_contents)*

---

**I чемпионат Узбекистана по «Заковату»** прошёл 24 декабря 2022 года в Ташкенте. Вопросы задавались на узбекском языке. <a id="zakovat_2022"></a>

Победитель: **Espero (Ташкент)**

*Состав команды Espero (Ташкент) неизвестен. Если вы что-то о нём знаете, напишите, пожалуйста, на <chgknews.info@gmail.com>.*

Второе место заняла команда Benom (Ташкент), третье — Bingo (Ташкент).

*[К оглавлению](#zakovat_contents)*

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
<tr><td>2026</td><td>V чемпионат Узбекистана по «Заковат»</td><td>неизвестны составы победителя и обладателей второго и третьего мест.</td></tr>
<tr><td>2026</td><td>IV чемпионат Узбекистана по ЭК</td><td>неизвестны составы победителя и обладателей второго и третьего мест.</td></tr>
<tr><td>2025</td><td>IV чемпионат Узбекистана по «Заковат»</td><td>неизвестны составы победителя и обладателей второго и третьего мест.</td></tr>
<tr><td>2025</td><td>III чемпионат Узбекистана по ЭК</td><td>неизвестны составы победителя и обладателей второго и третьего мест.</td></tr>
<tr><td>2024</td><td>III чемпионат Узбекистана по «Заковат»</td><td>неизвестны составы победителя и обладателей второго и третьего мест.</td></tr>
<tr><td>2024</td><td>II чемпионат Узбекистана по ЭК</td><td>неизвестны составы победителя и обладателей второго и третьего мест.</td></tr>
<tr><td>2023</td><td>II чемпионат Узбекистана по «Заковат»</td><td>неизвестны составы победителя и обладателей второго и третьего мест.</td></tr>
<tr><td>2023</td><td>I чемпионат Узбекистана по ЭК</td><td>неизвестны составы победителя и обладателей второго и третьего мест.</td></tr>
<tr><td>2022</td><td>I чемпионат Узбекистана по «Заковат»</td><td>неизвестны составы победителя и обладателей второго и третьего мест.</td></tr>
</tbody>
</table>

<div class="country-tab-end"></div>
