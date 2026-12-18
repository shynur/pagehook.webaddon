<https://docs.soliditylang.org>:

```js
await new Promise(r => setTimeout(r, 1e3))
document.querySelector("body > div.unified-wrapper > div.unified-header > div").remove()
document.querySelector("body > readthedocs-flyout").remove()
document.querySelector("#content > div > div:nth-child(1)").remove()
document.querySelector("#content > div > div > div > section > h1").remove()
document.querySelector("body > div.unified-wrapper > div.wy-grid-for-nav > nav > div > div.wy-side-nav-search > div.switch-menus").remove()
document.querySelector("#rtd-search-form > input[type=text]:nth-child(1)").placeholder=''
document.querySelector("#content > div > footer").remove()
;[...document.querySelector("body > div.unified-wrapper > div.wy-grid-for-nav > nav > div > div.wy-menu.wy-menu-vertical > ul:nth-child(10)").children].filter(c=>c.textContent.includes('Breaking Changes')).forEach(e=>e.remove())
document.querySelector("#content > div").style.margin=0
document.querySelector("body > div.unified-wrapper").style.margin=0
document.querySelector("#content").style.padding=0
document.querySelector("#content").style.marginTop=0
document.head.insertAdjacentHTML('beforeend', '<style>.unified-wrapper .wy-grid-for-nav .wy-nav-content .rst-content{max-width:none!important;margin-inline:0!important}</style>')
Object.assign(document.querySelector("body > div.unified-wrapper > div.wy-grid-for-nav > nav").style, {top:"0px"})
document.querySelector("body > div.unified-wrapper").style.setProperty("max-width", "none", "important")
```

---

<https://ethereum.org/developers>:

```js
await new Promise(r => setTimeout(r, 1e3))

document.querySelector("body > button")?.remove()

if (location.pathname.startsWith('/developers/docs/')) {
    ;[...document.querySelectorAll('*')].find(el => el.textContent==='On this page')?.remove()
    ;[...document.querySelectorAll('*')].find(el => el.textContent==='On this page')?.remove()
    document.querySelector("body > div > footer").remove()
    document.querySelector("#main-content > aside").remove()
    document.querySelector("body > div > div > div > main > nav").remove()
    document.querySelector("body > div > div > div > main > aside").remove()
    document.querySelector("body > div > nav").remove()
    document.querySelector("body > div > div > div > nav > a").remove()
    document.querySelector("#main-content > div:nth-child(2)").remove()
    ;[...document.querySelectorAll('*')].find(el => el.textContent==='Know of a community resource that helped you? Edit this page and add it!')?.remove()
    document.querySelector("body > div > div > div").remove()
    ;[...document.querySelectorAll('a')].flatMap(a => [...a.children].filter(e => e.matches('svg[data-label="arrow"]') && e.previousElementSibling?.matches('span')).flatMap(svg => [svg, svg.previousElementSibling])).forEach(e=>e.remove())
}
if (/^\/developers\/tutorials\/.+$/.test(location.pathname)) {
    document.querySelector("body > div > nav:nth-child(1)").remove()
    document.querySelector("#main-content > nav").remove()
    document.querySelector("#main-content > div.items-center").remove()
    ;[...document.querySelectorAll('*')].find(el => el.textContent==='On this page')?.remove()
    ;[...document.querySelectorAll('*')].find(el => el.textContent==='On this page')?.remove()
    document.querySelector("body > div > footer").remove()
    document.querySelector("#main-content > aside").remove()
    document.querySelector("body > div > div > main > aside").remove()
}
if (location.pathname==='/web3/') {
    document.querySelector("body > div > nav:nth-child(1)").remove()
    document.querySelector("#main-content > div.items-center").remove()
    ;[...document.querySelectorAll('*')].find(el => el.textContent==='On this page')?.remove()
    ;[...document.querySelectorAll('*')].find(el => el.textContent==='On this page')?.remove()
    document.querySelector("body > div > footer").remove()
    document.querySelector("#main-content > aside").remove()
    document.querySelector("body > div > div > main > aside").remove()
}
```

<https://vitalik.eth.limo>:

```js
document.querySelector("#color-mode-switch").remove()

if (document.querySelector("#doc > small:nth-child(8)").textContent==='See all posts') {
    document.querySelector("#doc > small:nth-child(8)").remove()
    document.querySelector("#doc").style.maxWidth='99999999px'
    document.querySelector("#doc").style.padding=0
    document.querySelector("#doc").style.margin=0
}
```
