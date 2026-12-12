[Element] Search autocomplete (429, Inputs & Search)
[What it does] Type into a search field with a ⌘K hint and four suggestions pop open below, the matching letters in bold. Press ↑↓ and the selection bar springs from row to row; press Enter and the list folds away as the field fills in.
[How to use it] Type “desi”, then choose with ↑↓ and Enter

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
<!-- Lucian UX/UI Prompt #429 · MIT License (c) 2026 Seokwoooo · https://lucianlabs.dev/uxui-prompt/#429 -->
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
.u429{position:relative;width:340px;height:300px}
.u429-w{position:absolute;left:20px;right:20px;top:34px}
.u429-f{position:relative;z-index:2;display:flex;align-items:center;gap:10px;height:48px;padding:0 9px 0 15px;border-radius:14px;background:var(--ux-surface);background:light-dark(var(--ux-surface),var(--ux-surface-2));box-shadow:0 0 0 1px var(--ux-line-2),0 10px 24px -14px var(--ux-shadow-strong);cursor:text;transition:box-shadow .2s var(--ux-ease)}
.u429-f:focus-within,.u429.is-open .u429-f{box-shadow:0 0 0 1.5px var(--ux-accent),0 0 0 5px var(--ux-accent-soft),0 10px 24px -14px var(--ux-shadow-strong)}
.u429-f>svg{flex:none;width:18px;height:18px;fill:none;stroke:var(--ux-ink-3);stroke-width:2;stroke-linecap:round}
.u429-in{flex:1;min-width:0;height:100%;padding:0;border:0;background:none;outline:none;font-size:15px;font-weight:500;color:var(--ux-ink)}
.u429-in::placeholder{color:var(--ux-ink-3);opacity:1}
.u429 .u429-in:focus-visible{outline:none}
.u429-kb{flex:none;height:24px;padding:0 7px;border-radius:7px;display:grid;place-items:center;background:var(--ux-surface-2);background:light-dark(var(--ux-surface-2),var(--ux-surface-3));box-shadow:inset 0 0 0 1px var(--ux-line);font:inherit;font-size:11.5px;font-weight:600;color:var(--ux-ink-3)}
.u429-dd{position:relative;margin-top:8px;padding:6px;border-radius:14px;background:var(--ux-surface);background:light-dark(var(--ux-surface),var(--ux-surface-2));box-shadow:0 0 0 1px var(--ux-line-2),0 22px 44px -18px var(--ux-shadow-strong);transform-origin:50% 0;opacity:0;transform:translateY(-8px) scale(.96);visibility:hidden;transition:opacity .16s var(--ux-ease),transform .2s var(--ux-ease),visibility 0s linear .2s}
.u429.is-open .u429-dd{opacity:1;transform:none;visibility:visible;transition:opacity .18s var(--ux-ease),transform .5s cubic-bezier(.3,1.4,.5,1),visibility 0s}
.u429-pill{position:absolute;left:6px;right:6px;top:6px;height:40px;border-radius:10px;background:color-mix(in srgb,var(--ux-ink) 7%,transparent);transform:translateY(var(--py,0px));opacity:var(--po,0);transition:transform .45s cubic-bezier(.3,1.5,.5,1),opacity .15s}
.u429-lb{position:relative}
.u429-o{position:relative;display:flex;align-items:center;gap:11px;height:40px;padding:0 10px;border-radius:10px;cursor:pointer;color:var(--ux-ink-2)}
.u429.is-open .u429-o{animation:u429-row .45s cubic-bezier(.3,1.4,.5,1) both;animation-delay:calc(var(--i) * 35ms)}
@keyframes u429-row{from{opacity:0;transform:translateY(-6px)}}
.u429-o[aria-selected="true"]{color:var(--ux-ink)}
.u429-ic{flex:none;width:26px;height:26px;border-radius:8px;display:grid;place-items:center;background:var(--ux-surface-2);background:light-dark(var(--ux-surface-2),var(--ux-surface-3));color:var(--ux-ink-2)}
.u429-ic svg{width:14px;height:14px;fill:none;stroke:currentColor;stroke-width:1.9;stroke-linecap:round;stroke-linejoin:round}
.u429-ic.is-av{border-radius:50%;background:var(--ux-accent-soft);color:var(--ux-accent);font-size:11px;font-weight:700}
.u429-t{flex:1;min-width:0;font-size:13.5px;font-weight:500;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.u429-t mark{background:none;color:var(--ux-ink);font-weight:700}
.u429-m{flex:none;font-size:11.5px;color:var(--ux-ink-3)}
.u429-en{flex:none;width:20px;height:20px;border-radius:6px;display:grid;place-items:center;box-shadow:inset 0 0 0 1px var(--ux-line-2);font-size:11px;color:var(--ux-ink-3);opacity:0;transform:scale(.6);transition:opacity .15s,transform .35s cubic-bezier(.34,1.7,.5,1)}
.u429-o[aria-selected="true"] .u429-en{opacity:1;transform:none}
.u429-no{padding:12px 10px;font-size:13px;color:var(--ux-ink-3)}
.u429-live{position:absolute;width:1px;height:1px;overflow:hidden;clip-path:inset(50%);white-space:nowrap}
</style>
<div class="ux u429">
  <div class="u429-w">
    <label class="u429-f"><svg viewBox="0 0 24 24" aria-hidden="true"><circle cx="11" cy="11" r="6.5"/><path d="m20 20-4.2-4.2"/></svg><input class="u429-in" type="text" role="combobox" aria-expanded="false" aria-autocomplete="list" aria-label="Search" placeholder="Search docs, people, projects" value="desi" autocomplete="off" spellcheck="false"><kbd class="u429-kb" aria-hidden="true"></kbd></label>
    <div class="u429-dd"><i class="u429-pill" aria-hidden="true"></i><div class="u429-lb" role="listbox"></div></div>
  </div>
  <p class="u429-live" role="status"></p>
</div>

<script>
(function () {
  var root = document.currentScript.previousElementSibling;
  var q = function (s) { return root.querySelector(s); };
  var input = q('.u429-in'), kbd = q('.u429-kb'), pill = q('.u429-pill'), lb = q('.u429-lb'), live = q('.u429-live');
  var mac = /Mac|iPhone|iPad/.test(navigator.platform || navigator.userAgent || '');
  var uid = 'u429' + Math.random().toString(36).slice(2, 7);
  lb.id = uid + 'lb'; input.setAttribute('aria-controls', lb.id);
  kbd.textContent = mac ? '⌘K' : 'Ctrl K';
  var T = { none: 'No results', count: '{n} results' };
  var P = { doc: '<path d="M14 3H7.5A2.5 2.5 0 0 0 5 5.5v13A2.5 2.5 0 0 0 7.5 21h9a2.5 2.5 0 0 0 2.5-2.5V8z"/><path d="M14 3v5h5M9 13h6M9 17h4"/>', project: '<rect x="3.5" y="3.5" width="17" height="17" rx="4"/><path d="M8.5 8v8M12 8v5M15.5 8v3"/>', job: '<rect x="3.5" y="7" width="17" height="12.5" rx="2.5"/><path d="M9 7V5.5A1.5 1.5 0 0 1 10.5 4h3A1.5 1.5 0 0 1 15 5.5V7"/>' };
  var DATA = [['doc', 'Design system guide', 'Design'], ['doc', 'Design review checklist', 'Design'], ['project', 'Design tokens v2', 'Project'], ['job', 'Hiring: product designer', 'Careers'], ['doc', 'Payment error playbook', 'Engineering'], ['doc', 'Onboarding guide', 'People'], ['project', 'H2 roadmap', 'Product'], ['person', 'Seoyeon Han', 'Designer']];
  var list = [], act = -1;
  function esc(s) { return String(s).replace(/[&<>"]/g, function (c) { return { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;' }[c]; }); }
  function hl(s, t) { var i = s.toLowerCase().indexOf(t); return i < 0 ? esc(s) : esc(s.slice(0, i)) + '<mark>' + esc(s.slice(i, i + t.length)) + '</mark>' + esc(s.slice(i + t.length)); }
  function setOpen(v) { root.classList.toggle('is-open', v); input.setAttribute('aria-expanded', v ? 'true' : 'false'); if (!v) input.removeAttribute('aria-activedescendant'); }
  function render() {
    var t = input.value.trim().toLowerCase();
    if (!t) { list = []; setOpen(false); return; }
    list = DATA.filter(function (d) { return d[1].toLowerCase().indexOf(t) >= 0 || d[2].toLowerCase().indexOf(t) >= 0; })
      .sort(function (a, b) { return (a[1].toLowerCase().indexOf(t) === 0 ? 0 : 1) - (b[1].toLowerCase().indexOf(t) === 0 ? 0 : 1); }).slice(0, 4);
    lb.innerHTML = list.length ? list.map(function (d, i) {
      var ic = d[0] === 'person' ? '<span class="u429-ic is-av" aria-hidden="true">' + esc(d[1].charAt(0)) + '</span>' : '<span class="u429-ic" aria-hidden="true"><svg viewBox="0 0 24 24">' + P[d[0]] + '</svg></span>';
      return '<div class="u429-o" role="option" id="' + uid + i + '" aria-selected="false" style="--i:' + i + '">' + ic + '<span class="u429-t">' + hl(d[1], t) + '</span><span class="u429-m">' + esc(d[2]) + '</span><span class="u429-en" aria-hidden="true">↵</span></div>';
    }).join('') : '<div class="u429-no">' + T.none + '</div>';
    var was = root.classList.contains('is-open');
    setOpen(true);
    if (!was) Array.prototype.forEach.call(lb.children, function (o) { o.style.animation = 'none'; void o.offsetWidth; o.style.animation = ''; });
    act = list.length ? 0 : -1;
    paint(true);
    live.textContent = list.length ? T.count.replace('{n}', list.length) : T.none;
  }
  function paint(jump) {
    Array.prototype.forEach.call(lb.querySelectorAll('.u429-o'), function (o, i) { o.setAttribute('aria-selected', i === act ? 'true' : 'false'); });
    if (jump) { pill.style.transition = 'none'; void pill.offsetWidth; }
    pill.style.setProperty('--py', (Math.max(0, act) * 40) + 'px');
    pill.style.setProperty('--po', act >= 0 ? 1 : 0);
    if (jump) { void pill.offsetWidth; pill.style.transition = ''; }
    if (act >= 0) input.setAttribute('aria-activedescendant', uid + act); else input.removeAttribute('aria-activedescendant');
  }
  function choose(i) {
    var d = list[i];
    if (!d) return;
    input.value = d[1];
    setOpen(false);
    live.textContent = d[1];
  }
  input.addEventListener('input', render);
  input.addEventListener('click', function () { if (!root.classList.contains('is-open') && input.value.trim()) render(); });
  input.addEventListener('keydown', function (e) {
    var open = root.classList.contains('is-open');
    if ((e.key === 'ArrowDown' || e.key === 'ArrowUp') && list.length) {
      e.preventDefault();
      if (!open) { render(); return; }
      act = (act + (e.key === 'ArrowDown' ? 1 : -1) + list.length) % list.length;
      paint(false);
    } else if (e.key === 'Enter' && open && act >= 0) { e.preventDefault(); choose(act); }
    else if (e.key === 'Escape' && open) { e.preventDefault(); e.stopPropagation(); setOpen(false); }
  });
  root.addEventListener('keydown', function (e) {
    if ((e.metaKey || e.ctrlKey) && (e.key === 'k' || e.key === 'K')) { e.preventDefault(); input.focus({ preventScroll: true }); input.select(); }
  });
  q('.u429-dd').addEventListener('mousedown', function (e) { e.preventDefault(); });
  lb.addEventListener('pointermove', function (e) {
    var o = e.target.closest('.u429-o');
    if (!o) return;
    var i = Array.prototype.indexOf.call(lb.children, o);
    if (i !== act) { act = i; paint(false); }
  });
  lb.addEventListener('click', function (e) { var o = e.target.closest('.u429-o'); if (o) choose(Array.prototype.indexOf.call(lb.children, o)); });
  root.addEventListener('focusout', function (e) { if (e.relatedTarget && !root.contains(e.relatedTarget)) setOpen(false); });
  render();
})();
</script>
--- Code end ---

[Note] If the lucian-uxui skill is installed, Claude Code can bring in the same element by number: "/lucian-uxui add element #429".
