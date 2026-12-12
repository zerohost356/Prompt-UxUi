[Element] Thinking text (453, Loading & Progress)
[What it does] The “Thinking…” line an AI shows before it answers. A soft light sweeps across the words while the star beside them slowly turns and breathes. Tap it to expand and the thoughts stream in one line at a time; when it’s done it folds itself away and settles into a calm “Thought for 4s”. You can still tap it afterwards to read the thoughts again.
[How to use it] Tap “Thinking…” to expand it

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
<!-- Lucian UX/UI Prompt #453 · MIT License (c) 2026 Seokwoooo · https://lucianlabs.dev/uxui-prompt/#453 -->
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
.u453{position:relative;width:340px;height:300px}
.u453-w{position:absolute;left:58px;width:250px;top:116px}
.u453-h{display:inline-flex;align-items:center;gap:8px;height:34px;margin-left:-9px;padding:0 9px;border:0;border-radius:11px;background:none;font-size:15px;font-weight:500;letter-spacing:-.01em;color:var(--ux-ink-2);transition:background-color .2s var(--ux-ease),color .2s var(--ux-ease)}
.u453-h:hover{background:color-mix(in srgb,var(--ux-ink) 6%,transparent);color:var(--ux-ink)}
.u453 .u453-h:focus-visible{outline:2px solid var(--ux-accent);outline-offset:1px}
.u453-ic{flex:none;width:18px;height:18px;color:var(--ux-accent);transition:color .5s var(--ux-ease)}
.u453-ic svg{display:block;width:18px;height:18px;fill:currentColor}
.u453.is-done .u453-ic{color:var(--ux-ink-3)}
.u453-tx{display:grid}
.u453-tx>span{grid-area:1/1;white-space:nowrap;transition:opacity .4s var(--ux-ease),transform .5s var(--ux-ease),filter .4s var(--ux-ease)}
.u453-a{color:var(--ux-ink-3);background:linear-gradient(100deg,var(--ux-ink-3) 0 36%,var(--ux-ink) 50%,var(--ux-ink-3) 64% 100%);background-size:280% 100%;background-position:100% 0;-webkit-background-clip:text;background-clip:text;-webkit-text-fill-color:transparent;animation:u453-sh 1.9s cubic-bezier(.45,0,.55,1) infinite}
@keyframes u453-sh{to{background-position:0 0}}
.u453-b{opacity:0;transform:translateY(7px);filter:blur(3px)}
.u453.is-done .u453-a{opacity:0;transform:translateY(-7px);filter:blur(3px)}
.u453.is-done .u453-b{opacity:1;transform:none;filter:none}
.u453-cv{flex:none;width:15px;height:15px;margin-left:-2px;fill:none;stroke:currentColor;stroke-width:2;stroke-linecap:round;stroke-linejoin:round;opacity:.75;transition:transform .45s cubic-bezier(.3,1.5,.5,1)}
.u453-h[aria-expanded="true"] .u453-cv{transform:rotate(90deg)}
.u453-pn{display:grid;grid-template-rows:0fr;transition:grid-template-rows .5s cubic-bezier(.3,.9,.3,1)}
.u453-h[aria-expanded="true"]+.u453-pn{grid-template-rows:1fr}
.u453-in{min-height:0;overflow:hidden}
.u453-ls{margin:6px 0 2px 8px;padding:1px 0 1px 17px;border-left:1.5px solid var(--ux-line-2);opacity:0;transform:translateY(-4px);transition:opacity .3s var(--ux-ease),transform .45s var(--ux-ease)}
.u453-h[aria-expanded="true"]+.u453-pn .u453-ls{opacity:1;transform:none;transition-delay:.06s}
.u453-ln{display:grid;grid-template-rows:0fr;opacity:0;transform:translateY(5px);filter:blur(3px);transition:grid-template-rows .45s var(--ux-ease),opacity .45s var(--ux-ease) .08s,transform .55s cubic-bezier(.3,1.4,.5,1) .08s,filter .45s var(--ux-ease) .08s}
.u453-ln.is-on{grid-template-rows:1fr;opacity:1;transform:none;filter:none}
.u453-ln>span{min-height:0;overflow:hidden}
.u453-ln>span>span{display:block;padding:3px 0;font-size:13.5px;line-height:20px;color:var(--ux-ink-2);transition:color .5s var(--ux-ease)}
.u453.is-done .u453-ln>span>span{color:var(--ux-ink-3)}
.u453-live{position:absolute;width:1px;height:1px;overflow:hidden;clip-path:inset(50%);white-space:nowrap}
</style>
<div class="ux u453">
  <div class="u453-w">
    <button type="button" class="u453-h" aria-expanded="false">
      <span class="u453-ic" aria-hidden="true"><svg viewBox="0 0 24 24"><path d="M12 1.6c.8 5.3 5.1 9.6 10.4 10.4-5.3.8-9.6 5.1-10.4 10.4C11.2 17.1 6.9 12.8 1.6 12 6.9 11.2 11.2 6.9 12 1.6Z"/></svg></span>
      <span class="u453-tx"><span class="u453-a">Thinking…</span><span class="u453-b" aria-hidden="true">Thought for 4s</span></span>
      <svg class="u453-cv" viewBox="0 0 24 24" aria-hidden="true"><path d="m9.5 6 6 6-6 6"/></svg>
    </button>
    <div class="u453-pn">
      <div class="u453-in">
        <div class="u453-ls">
          <p class="u453-ln"><span><span>Do the east and west on separate days</span></span></p>
          <p class="u453-ln"><span><span>Rain on day two, so keep it indoors</span></span></p>
          <p class="u453-ln"><span><span>Finish the last day near the airport</span></span></p>
        </div>
      </div>
    </div>
  </div>
  <p class="u453-live" role="status"></p>
</div>

<script>
(function () {
  var root = document.currentScript.previousElementSibling;
  var h = root.querySelector('.u453-h'), pn = root.querySelector('.u453-pn'), ic = root.querySelector('.u453-ic svg');
  var a = root.querySelector('.u453-a'), b = root.querySelector('.u453-b'), live = root.querySelector('.u453-live');
  var lns = [].slice.call(root.querySelectorAll('.u453-ln'));
  var rm = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  var uid = 'u453' + Math.random().toString(36).slice(2, 7);
  pn.id = uid;
  h.setAttribute('aria-controls', uid);
  var T = { done: 'Thought for 4 seconds' };
  var SPIN = 2400, THINK = 4000;
  var spin = null;
  function later(fn, ms) { setTimeout(function () { if (root.isConnected) fn(); }, rm ? 0 : ms); }
  function setOpen(v) { h.setAttribute('aria-expanded', v ? 'true' : 'false'); }
  h.addEventListener('click', function () { setOpen(h.getAttribute('aria-expanded') !== 'true'); });
  h.addEventListener('keydown', function (e) {
    if (e.key === 'Escape' && h.getAttribute('aria-expanded') === 'true') { e.preventDefault(); e.stopPropagation(); setOpen(false); }
  });
  if (!rm && ic.animate) spin = ic.animate([{ transform: 'rotate(0deg) scale(1)' }, { transform: 'rotate(180deg) scale(.78)' }, { transform: 'rotate(360deg) scale(1)' }], { duration: SPIN, iterations: Infinity });
  [450, 1500, 2650].forEach(function (t, i) { later(function () { lns[i].classList.add('is-on'); }, t); });
  later(function () {
    root.classList.add('is-done');
    a.setAttribute('aria-hidden', 'true');
    b.removeAttribute('aria-hidden');
    setOpen(false);
    live.textContent = T.done;
    if (spin) {
      var p = ((spin.currentTime || 0) % SPIN) / SPIN, deg = p * 360, s = p < .5 ? 1 - .44 * p : .78 + .44 * (p - .5);
      spin.cancel();
      ic.animate([{ transform: 'rotate(' + deg + 'deg) scale(' + s + ')' }, { transform: 'rotate(' + (Math.ceil((deg + 25) / 90) * 90) + 'deg) scale(1)' }], { duration: 750, easing: 'cubic-bezier(.3,1.45,.5,1)', fill: 'forwards' });
    }
  }, THINK);
})();
</script>
--- Code end ---

[Note] If the lucian-uxui skill is installed, Claude Code can bring in the same element by number: "/lucian-uxui add element #453".
