[Element] Mobile header menu (412, Navigation)
[What it does] A phone-width header bar. Press the hamburger and its two bars become an X while the bar grows downward, dropping the menu links in turn and finishing with a Get started button.
[How to use it] Press the hamburger on the right to open and close the menu

Please add the UI element below to my project.

[Check first]
1. Find out the project’s framework (React, Next, Vue, Svelte, plain HTML, etc.), styling approach (CSS modules, Tailwind, global CSS) and existing theming approach (data-theme, a dark class, CSS variables).
2. Locate the file and any existing element at the insertion point first, and report where that element is used.

[How to apply]
3. Add it as a new component at the insertion point. If there is a replacement target, replace that element with the one below.
4. Keep existing data, props, event handlers, form values and accessibility attributes (labels, aria, keyboard support) as they are.
5. Port the structure, shapes and motion values (durations, curves, delays) of the code below as they are. Convert it into components and state for the framework, but do not guess a new design.
6. Map the --ux-* color tokens below to the project’s existing theme variables. Keep both the light and dark values and check both themes.
7. Keep styles inside this element’s class (.uNNN) and do not change global CSS or global scripts. Make sure the class names do not clash with existing ones.
8. Replace the sample copy and sample data with the project’s real data. Do not bring over gallery-only screens or demo code. Keep the one-line license comment at the top of the new component file.
9. Check that the feature and its final states still work with prefers-reduced-motion turned on.

[Report when done]
10. List the files you changed, behavior that differs from the old element, what you checked (both themes, mobile width, keyboard) and anything you could not check.

[Insertion point] Write the page or component name here
[Replacement target] Write the file path or component name of the existing element, or "none"

--- Code start (this whole code is the working original) ---
<!-- Lucian UX/UI Prompt #412 · MIT License (c) 2026 Seokwoooo · https://lucianlabs.dev/uxui-prompt/#412 -->
<style>
:root{
  color-scheme:light;
  --ux-page:#F4F2EE;
  --ux-surface:#FFFFFF;
  --ux-surface-2:#F5F3EF;
  --ux-surface-3:#EAE7E1;
  --ux-ink:#16151B;
  --ux-ink-2:#57535F;
  --ux-ink-3:#8E8A97;
  --ux-line:rgba(22,21,27,.09);
  --ux-line-2:rgba(22,21,27,.17);
  --ux-accent:#6A57F2;
  --ux-accent-2:#2F8FE0;
  --ux-accent-soft:rgba(106,87,242,.12);
  --ux-accent-ink:#FFFFFF;
  --ux-mint:#119C72;
  --ux-warn:#D6731E;
  --ux-danger:#D93A55;
  --ux-glass:rgba(255,255,255,.58);
  --ux-glass-line:rgba(255,255,255,.85);
  --ux-shadow:rgba(40,30,80,.14);
  --ux-shadow-strong:rgba(40,30,80,.3);
  --ux-grad:linear-gradient(120deg,#7B61FF,#3D8BFF 55%,#1FB89A);
  --ux-ease:cubic-bezier(.2,.8,.2,1);
  --ux-spring:cubic-bezier(.34,1.45,.64,1);
}
@media (prefers-color-scheme:dark){
  :root:not([data-theme="light"]){
    color-scheme:dark;
    --ux-page:#07080D;
    --ux-surface:#13141C;
    --ux-surface-2:#1A1B25;
    --ux-surface-3:#252632;
    --ux-ink:#F4F0E8;
    --ux-ink-2:rgba(244,240,232,.68);
    --ux-ink-3:rgba(244,240,232,.42);
    --ux-line:rgba(255,255,255,.08);
    --ux-line-2:rgba(255,255,255,.16);
    --ux-accent:#B7A4FF;
    --ux-accent-2:#7DB4FF;
    --ux-accent-soft:rgba(183,164,255,.15);
    --ux-accent-ink:#0B0C12;
    --ux-mint:#7EE8C0;
    --ux-warn:#FFB26B;
    --ux-danger:#FF7D8C;
    --ux-glass:rgba(255,255,255,.07);
    --ux-glass-line:rgba(255,255,255,.18);
    --ux-shadow:rgba(0,0,0,.45);
    --ux-shadow-strong:rgba(0,0,0,.72);
    --ux-grad:linear-gradient(120deg,#B7A4FF,#7DB4FF 55%,#A5F2D3);
  }
}
:root[data-theme="dark"]{
  color-scheme:dark;
  --ux-page:#07080D;
  --ux-surface:#13141C;
  --ux-surface-2:#1A1B25;
  --ux-surface-3:#252632;
  --ux-ink:#F4F0E8;
  --ux-ink-2:rgba(244,240,232,.68);
  --ux-ink-3:rgba(244,240,232,.42);
  --ux-line:rgba(255,255,255,.08);
  --ux-line-2:rgba(255,255,255,.16);
  --ux-accent:#B7A4FF;
  --ux-accent-2:#7DB4FF;
  --ux-accent-soft:rgba(183,164,255,.15);
  --ux-accent-ink:#0B0C12;
  --ux-mint:#7EE8C0;
  --ux-warn:#FFB26B;
  --ux-danger:#FF7D8C;
  --ux-glass:rgba(255,255,255,.07);
  --ux-glass-line:rgba(255,255,255,.18);
  --ux-shadow:rgba(0,0,0,.45);
  --ux-shadow-strong:rgba(0,0,0,.72);
  --ux-grad:linear-gradient(120deg,#B7A4FF,#7DB4FF 55%,#A5F2D3);
}

.ux,.ux *,.ux *::before,.ux *::after{box-sizing:border-box}
.ux{
  font-family:"Pretendard Variable",Pretendard,-apple-system,BlinkMacSystemFont,"Apple SD Gothic Neo","Segoe UI",Roboto,"Noto Sans KR",sans-serif;
  color:var(--ux-ink);-webkit-font-smoothing:antialiased;letter-spacing:-.01em;
  -webkit-tap-highlight-color:transparent;
  word-break:keep-all;overflow-wrap:break-word;
}

:where(.ux) :is(button,input,textarea,select){font:inherit;color:inherit}
:where(.ux) button{cursor:pointer}
.ux :focus-visible{outline:2px solid var(--ux-accent);outline-offset:3px}
.ux [hidden]{display:none!important}

@media (prefers-reduced-motion:reduce){
  .ux,.ux *,.ux *::before,.ux *::after{
    animation-duration:.001ms!important;animation-iteration-count:1!important;
    transition-duration:.001ms!important;scroll-behavior:auto!important;
  }
}
</style>

<style>
.u412{position:relative;width:340px;height:300px;display:flex;align-items:center;justify-content:center;color:var(--ux-ink)}

.u412-cd{width:292px;border-radius:18px;background:var(--ux-surface);box-shadow:0 0 0 1px var(--ux-line),0 1px 2px var(--ux-shadow),0 18px 40px -22px var(--ux-shadow-strong);overflow:hidden}
.u412-br{display:flex;align-items:center;justify-content:space-between;height:52px;padding:0 8px 0 16px}
.u412-logo{display:flex;align-items:center;gap:7px;color:var(--ux-ink);text-decoration:none;font-size:15px;font-weight:800;letter-spacing:-.03em;border-radius:7px}
.u412-mk{display:grid;place-items:center;width:22px;height:22px;border-radius:7px;background:linear-gradient(135deg,#8B7BFF,#3D8BFF);box-shadow:inset 0 0 0 1px rgba(255,255,255,.2)}
.u412-mk svg{width:14px;height:14px;fill:none;stroke:#fff;stroke-width:1.8;stroke-linecap:round}
.u412-bg{position:relative;display:grid;place-items:center;width:38px;height:38px;border:0;border-radius:11px;background:none;color:var(--ux-ink);transition:background-color .2s,transform .3s var(--ux-spring)}
.u412-bg:hover{background:var(--ux-surface-2)}
.u412-bg:active{transform:scale(.9)}
.u412-bg i{position:absolute;left:11px;width:16px;height:1.75px;border-radius:2px;background:currentColor;transition:transform .55s cubic-bezier(.3,1.6,.5,1)}
.u412-bg i:first-child{transform:translateY(-3.5px)}
.u412-bg i:last-child{transform:translateY(3.5px)}
.u412.is-open .u412-bg i:first-child{transform:rotate(45deg)}
.u412.is-open .u412-bg i:last-child{transform:rotate(-45deg)}
.u412-sh{display:grid;grid-template-rows:0fr;transition:grid-template-rows .5s cubic-bezier(.25,1,.35,1)}
.u412.is-open .u412-sh{grid-template-rows:1fr}
.u412-sh>div{min-height:0;overflow:hidden}
.u412-ln{margin:0;padding:2px 8px 0;list-style:none;border-top:1px solid var(--ux-line)}
.u412-ln li,.u412-go{opacity:0;transform:translateY(-10px);transition:opacity .15s,transform .2s}
.u412.is-open .u412-ln li,.u412.is-open .u412-go{opacity:1;transform:none;transition:opacity .35s var(--ux-ease) calc(90ms + var(--i) * 55ms),transform .6s cubic-bezier(.3,1.5,.5,1) calc(90ms + var(--i) * 55ms)}
.u412-ln a{display:flex;align-items:center;justify-content:space-between;height:40px;padding:0 10px;border-radius:11px;color:var(--ux-ink);text-decoration:none;font-size:15px;font-weight:700;letter-spacing:-.02em;transition:background-color .2s}
.u412-ln a:hover{background:var(--ux-surface-2)}
.u412-ln svg{width:14px;height:14px;fill:none;stroke:var(--ux-ink-3);stroke-width:1.8;stroke-linecap:round;stroke-linejoin:round;transition:transform .35s var(--ux-spring),stroke .2s}
.u412-ln a:hover svg{transform:translateX(3px);stroke:var(--ux-ink)}
.u412-go{display:flex;align-items:center;justify-content:center;height:40px;margin:6px 14px 14px;border-radius:12px;background:var(--ux-ink);color:var(--ux-surface);text-decoration:none;font-size:13px;font-weight:750}
.u412-go:active{transform:scale(.97)!important}
.u412 a:focus-visible,.u412 button:focus-visible{outline:2px solid var(--ux-accent);outline-offset:2px}
@media (prefers-reduced-motion:reduce){.u412-sh,.u412-ln li,.u412-go,.u412-bg i{transition:none!important}}
</style>
<div class="ux u412">
  <header class="u412-cd">
    <div class="u412-br">
      <a class="u412-logo" href="#" aria-label="Haru home"><span class="u412-mk" aria-hidden="true"><svg viewBox="0 0 14 14"><path d="M3 8.9a4 4 0 0 1 8 0"/><path d="M1.8 11.4h10.4"/></svg></span>Haru</a>
      <button class="u412-bg" type="button" aria-expanded="false" aria-label="Open menu"><i></i><i></i></button>
    </div>
    <nav class="u412-sh" aria-label="Main"><div>
      <ul class="u412-ln">
        <li style="--i:0"><a href="#">Product<svg viewBox="0 0 14 14" aria-hidden="true"><path d="m5.5 3 4 4-4 4"/></svg></a></li>
        <li style="--i:1"><a href="#">Pricing<svg viewBox="0 0 14 14" aria-hidden="true"><path d="m5.5 3 4 4-4 4"/></svg></a></li>
        <li style="--i:2"><a href="#">Customers<svg viewBox="0 0 14 14" aria-hidden="true"><path d="m5.5 3 4 4-4 4"/></svg></a></li>
        <li style="--i:3"><a href="#">Blog<svg viewBox="0 0 14 14" aria-hidden="true"><path d="m5.5 3 4 4-4 4"/></svg></a></li>
      </ul>
      <a class="u412-go" href="#" style="--i:4">Get started free</a>
    </div></nav>
  </header>
</div>

<script>
(function () {
  var root = document.currentScript.previousElementSibling;
  var bg = root.querySelector('.u412-bg'), sh = root.querySelector('.u412-sh');
  var uid = 'u412-' + Math.random().toString(36).slice(2, 7);
  var open = false;
  sh.id = uid + '-m'; bg.setAttribute('aria-controls', sh.id);
  sh.inert = true;
  function set(v, back) {
    open = v;
    root.classList.toggle('is-open', v);
    bg.setAttribute('aria-expanded', String(v));
    bg.setAttribute('aria-label', v ? 'Close menu' : 'Open menu');
    sh.inert = !v;
    if (back) bg.focus({ preventScroll: true });
  }
  bg.addEventListener('click', function () { set(!open); });
  root.addEventListener('keydown', function (e) { if (e.key === 'Escape' && open) { e.preventDefault(); e.stopPropagation(); set(false, true); } });
  root.querySelectorAll('a').forEach(function (a) {
    a.addEventListener('click', function (e) { e.preventDefault(); if (sh.contains(a)) set(false, true); });
  });
})();
</script>
--- Code end ---

[Note] If the lucian-uxui skill is installed, Claude Code can bring in the same element by number: "/lucian-uxui add element #412".
