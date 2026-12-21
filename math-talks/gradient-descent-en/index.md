---
layout: default
title: "Gradient Descent: From Derivatives to Convergence"
lang: en
permalink: /math-talks/gradient-descent-en/
toc: true
---

# Gradient Descent: From Derivatives to Convergence

## 1. Fitting a function to data

Given training pairs $$(x_i,y_i)$$, adjust $$\theta$$ so that predictions $$\widehat y_i=f(x_i;\theta)$$ approximate the targets $$y_i$$.

## 2. Loss functions

For $$N$$ samples, let $$e_i=\widehat y_i-y_i$$. Training minimizes the average loss.

**Mean squared error (MSE) and mean absolute error (MAE)**

$$
\mathrm{MSE}=\frac1N\sum_{i=1}^N e_i^2,\qquad
\mathrm{MAE}=\frac1N\sum_{i=1}^N |e_i|.
$$

**Huber loss** grows quadratically in $$\lvert e\rvert$$ up to the threshold $$k>0$$ and linearly beyond it.

$$
\ell_k(e)=
\begin{cases}
e^2/2,& |e|\le k,\\
k(|e|-k/2),& |e|>k.
\end{cases}
$$

**Cross-entropy** is $$-\ln p$$ for a sample whose correct class has predicted probability $$p$$.

## 3. Gradient descent

When a direct solution is impractical, gradient descent updates the parameters iteratively.

### 3.1 Derivatives

$$L'(w)$$ is the slope of the tangent to the loss curve at $$w$$.

$$
L'(w)=\lim_{h\to0}\frac{L(w+h)-L(w)}{h}.
$$

**Differentiation rules** for a constant $$c$$ and differentiable functions $$u(w),v(w)$$

$$
\begin{aligned}
(c)'&=0, & (w)'&=1, & (w^2)'&=2w,\\
(cu)'&=cu', & (u\pm v)'&=u'\pm v', & (u^2)'&=2u\,u'.
\end{aligned}
$$

### 3.2 Partial derivatives and the gradient

A **partial derivative** measures the rate of change with respect to one variable, holding the others fixed. The **gradient** collects these derivatives. For $$L(b,w)=(b+2w-5)^2$$,

$$
\begin{aligned}
\frac{\partial L}{\partial b}&=2(b+2w-5),\\
\frac{\partial L}{\partial w}&=4(b+2w-5),\\
\nabla L(1,1)&=(-4,-8).
\end{aligned}
$$

### 3.3 The learning rate

At step $$n$$, the learning rate $$\eta>0$$ scales the update to $$w_n$$.

$$
w_{n+1}=w_n-\eta L'(w_n).
$$

Decrease $$w$$ for a positive derivative and increase it for a negative derivative.

### 3.4 Stopping criteria

Let $$L_n=L(w_n)$$. Both tests use the threshold $$T=1$$.

| Quantity | Stop when |
| --- | --- |
| Current loss | $$L_n\le 1$$ |
| Absolute change in loss | $$\lvert L_n-L_{n-1}\rvert\le 1$$ |

## 4. Linear regression with three observations

Fit $$h(t)=b+wt$$ to $$(10,1),(14,9),(16,10)$$ to estimate the temperature at 13:00. Each pair gives the hour and temperature in °C.

### 4.1 Mean squared error

$$
\begin{aligned}
e_1&=b+10w-1,\\
e_2&=b+14w-9,\\
e_3&=b+16w-10,\\
L(b,w)&=\frac{e_1^2+e_2^2+e_3^2}{3}.
\end{aligned}
$$

### 4.2 The exact solution

Each error is a linear expression in $$b$$ and $$w$$, so $$L(b,w)$$ is a convex quadratic. To find its minimum, set both partial derivatives to zero.

$$
\begin{aligned}
\frac{\partial L}{\partial b}
&=\frac23(e_1+e_2+e_3)=0,\\
\frac{\partial L}{\partial w}
&=\frac23(10e_1+14e_2+16e_3)=0.
\end{aligned}
$$

Substituting the three errors from Section 4.1 gives

$$
\begin{cases}
3b+40w=20,\\
40b+552w=296.
\end{cases}
$$

Solving this system gives

$$
w^*=\frac{11}{7},\qquad b^*=-\frac{100}{7},\qquad L^*=\frac67.
$$

The predicted temperature at 13:00 is $$h(13)=b^*+13w^*=43/7\approx6.14$$ °C.

### 4.3 Updating the slope only

Fix $$b=-100/7$$ and differentiate with respect to $$w$$.

$$
\begin{aligned}
L(w)&=\frac67+184\left(w-\frac{11}{7}\right)^2,\\
L'(w)&=368\left(w-\frac{11}{7}\right).
\end{aligned}
$$

**Example 4.1.** For $$w_0=18/7$$ and $$\eta=1/736$$, the derivative is $$L'(w_0)=368$$.

$$
\begin{aligned}
w_1&=\frac{18}{7}-\frac{368}{736}=\frac{29}{14},\\
L(w_0)&\approx184.86,\qquad L(w_1)\approx46.86.
\end{aligned}
$$

**Figure 1.** Drag **Initial slope** to inspect the tangent. Select **Step** to update.

<style>
.page-main-content mjx-container[display="true"] {overflow-x:auto;overflow-y:hidden;padding:0.3em 0}
.page-main-content table {display:block;max-width:100%;overflow-x:auto}
.ph-experiment {
  --foreground:#172d42; --muted-foreground:#496075;
  --viz-series-1:#05689c; --viz-series-2:#a7410b;
  background:#f6f9fc; color:var(--foreground); color-scheme:light;
  font: 15px/1.5 system-ui,sans-serif; font-variant-numeric:tabular-nums;
  margin:1em 0 2em; padding:clamp(10px,2vw,21px); border-radius:12px;
  border:1px solid #cbd8e3; min-width:0; overflow-wrap:anywhere;
}
.ph-experiment * {box-sizing:border-box;min-width:0}
.ph-experiment .viz-row {display:flex;gap:8px;align-items:center;flex-wrap:wrap}
.ph-experiment .btn,.ph-experiment .form-control,.ph-experiment .form-select {
  font:inherit; color:var(--foreground); background:#fff; border:1px solid #9baebe;
  border-radius:7px; padding:6px 10px; margin:0; max-width:100%;
}
.ph-experiment .btn,.ph-experiment summary {cursor:pointer}
.ph-experiment .btn:disabled {opacity:.55;cursor:default}
.ph-experiment .btn[aria-pressed="true"],.ph-experiment .btn-primary {background:#075a83;color:white;border-color:#075a83}
.ph-experiment .form-control,.ph-experiment .form-select,.ph-experiment .form-range,.ph-experiment .form-label {display:block;width:100%;accent-color:#075a83}
.ph-experiment .form-range {min-height:24px;margin:4px 0}
.ph-experiment .text-small {font-size:14px}
.ph-experiment .text-destructive {color:var(--viz-series-2)}
.ph-experiment summary {font-weight:600}
.ph-experiment svg {max-width:100%}
.ph-experiment .form-select.loss-range {width:auto}
.ph-experiment .range-note {color:var(--viz-series-2);font-weight:600}
.ph-experiment [hidden]{display:none!important}
@media(pointer:coarse){.ph-experiment .btn,.ph-experiment .form-range,.ph-experiment .form-control,.ph-experiment .form-select {min-height:44px;font-size:16px}}
</style>

<div class="ph-experiment" markdown="0" role="group" aria-label="Gradient descent lab">
<div id="ph-lab" lang="en" class="tabular-nums">
<style>
#ph-lab{display:grid;gap:12px;color:var(--foreground);min-width:0}
#ph-lab .pair{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(100%,175px),1fr));gap:10px 18px}
#ph-lab .pair>*{min-width:0}
#ph-lab svg{width:100%;display:block;font-size:12px}
#ph-lab .readout{display:flex;flex-wrap:wrap;gap:4px 20px}
#ph-lab .readout span{white-space:normal}
#ph-lab .key{color:var(--viz-series-2)}
#ph-lab .line{color:var(--viz-series-1)}
#ph-lab details[open] summary{margin-bottom:10px}
#ph-lab .config{display:grid;gap:10px}
</style>
<div class="viz-row" role="group" aria-label="View">
<button class="btn" data-v="w">Loss vs. w</button><button class="btn" data-v="b">Loss vs. b</button><button class="btn" data-v="L">Loss history</button><button class="btn" data-v="fit">Fitted line</button>
</div>
<div class="readout" aria-live="polite"><strong id="gd-n"></strong><span id="gd-w"></span><span id="gd-b"></span><strong class="line" id="gd-loss"></strong></div>
<div id="gd-scale">
<div class="viz-row text-small">
<label for="gd-ymax">Fixed loss axis</label>
<select class="form-select loss-range" id="gd-ymax">
<option value="4">0 – 4</option><option value="240">0 – 240</option><option value="1200" selected>0 – 1,200</option><option value="8000">0 – 8,000</option><option value="100000">0 – 100,000</option><option value="1000000">0 – 1,000,000</option>
</select>
<span class="range-note" id="gd-outside" role="status"></span>
</div></div>
<div><svg role="img" aria-label="Gradient descent"></svg><div class="readout text-small"><span id="gd-key"></span><span class="key" id="gd-tip"></span></div></div>
<div class="readout text-small"><span id="gd-gw"></span><span id="gd-gb"></span><span id="gd-pred"></span></div>
<div id="gd-next" class="text-small"></div>
<div class="viz-row"><button id="gd-play" class="btn btn-primary">Run</button><button id="gd-once" class="btn">Step</button><button id="gd-back" class="btn">Back</button><button id="gd-zero" class="btn">Restart</button><span id="gd-state" role="status"></span></div>
<label class="form-label">Iteration<input class="form-range" type="range" id="gd-nslider" min="0" max="80" step="1" value="0"></label>
<div class="pair">
<label class="form-label">Parameters to update<select class="form-select" id="gd-mode"><option value="w">Slope only (fixed b)</option><option value="both">Both w and b</option><option value="b">Intercept only (fixed w)</option></select></label>
<label class="form-label">Learning rate η (decimal or fraction)<input class="form-control" id="gd-eta" value="1/736"></label>
</div>
<div class="viz-row" aria-label="Learning rate presets"><button class="btn" data-rate>1/736</button><button class="btn" data-rate>1/368</button><button class="btn" data-rate>3/736</button><button class="btn" data-rate>1/184</button><button class="btn" data-rate>9/1472</button></div>
<div class="pair">
<div><label class="form-label">Initial slope w₀<input class="form-control" id="gd-w0" value="18/7"></label><input type="range" aria-label="Initial slope" class="form-range" id="gd-ws" min="-5" max="5" step="any"></div>
<div><label class="form-label">Initial intercept b₀<input class="form-control" id="gd-b0" value="-100/7"></label><input type="range" aria-label="Initial intercept" class="form-range" id="gd-bs" min="-40" max="40" step="any"></div>
</div>
<details><summary>Training data, prediction time, and stopping criteria</summary>
<div class="config">
<label class="form-label">Training set (one t, y pair per line)<textarea class="form-control" rows="3" id="gd-data">10, 1
14, 9
16, 10</textarea></label>
<div class="pair">
<label class="form-label">Prediction time t<input class="form-control" id="gd-time" value="13"></label>
<label class="form-label">Step limit (1–100,000)<input type="number" class="form-control" min="1" max="100000" id="gd-limit" value="80"></label>
<label class="form-label">Stopping criterion<select class="form-select" id="gd-rule"><option value="off">Step limit only</option><option value="grad">Active gradient norm ≤ T</option><option value="loss">Loss ≤ T</option><option value="diff">Absolute loss change ≤ T</option></select></label>
<label class="form-label">Stopping threshold T<input class="form-control" id="gd-eps" value="0.0001"></label>
<label class="form-label">Playback speed<select class="form-select" id="gd-speed"><option value="1">1 step per second</option><option value="5">5 steps per second</option><option value="25">25 steps per second</option><option value="250">250 steps per second</option><option value="5000">5000 steps per second</option></select></label>
</div></div></details>
<div class="viz-row"><button class="btn" id="gd-reset">Reset to Example 4.1</button><span class="text-small" id="gd-info"></span></div>
<div role="alert" id="gd-error" class="text-destructive" hidden></div>
</div>
<script>
(()=>{
const root=document.getElementById('ph-lab'),el=id=>root.querySelector('#gd-'+id),svg=root.querySelector('svg'),views=[...root.querySelectorAll('[data-v]')],presets=[...root.querySelectorAll('[data-rate]')];
const keys=['w0','b0','mode','eta','data','time','limit','rule','eps','speed'],values=()=>Object.fromEntries(keys.map(k=>[k,el(k).value])),defaults=values();
const put=(id,t)=>el(id).textContent=t,fmt=x=>Math.abs(x)<1e-13?'0':Math.abs(x)>=1e5||Math.abs(x)<.0001?x.toExponential(3):String(+x.toFixed(5));
function val(s){
 const p=s.trim().replaceAll('−','-').split('/');
 if(p.length>2||p.some(x=>!x.trim()))return NaN;
 const a=Number(p[0])/(p.length===1?1:Number(p[1]));
 return Number.isFinite(a)&&Math.abs(a)<=1e10?a:NaN;
}
let view='w',n=0,seq=[],timer=null,valid=false,end='',C;
function pause(){clearInterval(timer);timer=null;put('play','Run')}
function config(){
 const z=values(),rows=z.data.trim().split(/\n/).filter(s=>s.trim()).map(s=>s.trim().split(/[,，\s]+/).map(val));
 if(!rows.length||rows.length>500||rows.some(r=>r.length!==2||!r.every(Number.isFinite)))throw Error('Enter 1–500 pairs of numbers separated by commas or spaces, one pair per line.');
 for(const k of ['w0','b0','eta','time','eps','limit']){z[k]=val(z[k]);if(!Number.isFinite(z[k]))throw Error('Use decimals or fractions with magnitude at most 10¹⁰.')}
 if(z.eta<0||z.eps<0||!Number.isInteger(z.limit)||z.limit<1||z.limit>100000)throw Error('Use a nonnegative learning rate and tolerance and an integer step limit from 1 to 100,000.');
 z.rows=rows;z.a=0;z.c=0;z.y=0;z.xy=0;
 for(const [x,y] of rows){z.a+=x*x;z.c+=x;z.y+=y;z.xy+=x*y}
 for(const k of ['a','c','y','xy'])z[k]/=rows.length;
 return z
}
function loss(w,b){let s=0;for(const [x,y] of C.rows)s+=(b+w*x-y)**2;return s/C.rows.length}
function point(w,b){
 const gw=2*(C.a*w+C.c*b-C.xy),gb=2*(C.c*w+b-C.y),dw=C.mode==='b'?0:gw,db=C.mode==='w'?0:gb;
 return {w,b,gw,gb,L:loss(w,b),norm:Math.hypot(dw,db),nw:w-C.eta*dw,nb:b-C.eta*db}
}
function check(){
 const i=seq.length-1,p=seq[i];
 end=C.rule==='loss'&&p.L<=C.eps?'Loss threshold reached':C.rule==='grad'&&p.norm<=C.eps?'Gradient tolerance met':C.rule==='diff'&&i&&Math.abs(p.L-seq[i-1].L)<=C.eps?'Loss change within tolerance':i>=C.limit?'Step limit reached':Math.max(Math.abs(p.nw),Math.abs(p.nb))>1e30?'Paused at the numerical safety limit':'';
}
function seek(k){
 if(!valid)return;
 while(!end&&seq.length<=k){const p=seq.at(-1);seq.push(point(p.nw,p.nb));check()}
 n=Math.max(0,Math.min(seq.length-1,k));if(n===seq.length-1&&end)pause();draw()
}
function reset(k=0){
 pause();valid=false;
 try{C=config()}catch(e){put('error',e.message);el('error').hidden=false;put('state','Check the inputs');for(const id of ['once','back','play','nslider','zero'])el(id).disabled=true;return}
 valid=true;el('error').hidden=true;el('play').disabled=el('zero').disabled=el('nslider').disabled=false;
 for(const a of ['w','b']){let t=el(a+'s'),v=C[a+'0'],r=Math.max(a==='w'?5:40,Math.abs(v));t.min=-r;t.max=r;t.value=v}
 seq=[point(C.w0,C.b0)];check();seek(k)
}
function draw(){
 if(!valid)return;
 const p=seq[n],stop=n===seq.length-1&&end;
 put('n','Step '+n+'');put('w','w = '+fmt(p.w));put('b','b = '+fmt(p.b));put('loss','MSE = '+fmt(p.L));
 put('gw','∂L/∂w = '+fmt(p.gw));put('gb','∂L/∂b = '+fmt(p.gb));put('pred','h('+fmt(C.time)+') = '+fmt(p.b+p.w*C.time));
 put('next','Next update · w′ = '+fmt(p.nw)+' · b′ = '+fmt(p.nb)+' · MSE = '+fmt(loss(p.nw,p.nb)));
 put('state',stop||'');put('play',timer?'Pause':stop?'Replay':'Run');
 el('once').disabled=!!stop;el('back').disabled=!n;el('nslider').max=C.limit;el('nslider').value=n;
 views.forEach(t=>t.setAttribute('aria-pressed',String(view===t.dataset.v)));
 presets.forEach(t=>t.setAttribute('aria-pressed',String(C.eta===val(t.textContent))));
 const eig=C.mode==='both'?(1+C.a+Math.hypot(1-C.a,2*C.c))/2:C.mode==='w'?C.a:1;
 put('info',C.rows.length+(C.rows.length===1?' observation · ':' observations · ')+(eig?'Convergence range: 0 < η < '+(1/eig).toPrecision(6):'Loss is independent of w'));
 chart(p)
}
el('ymax').onchange=draw;
function chart(p){
 const W=Math.floor(svg.getBoundingClientRect().width);if(W<1)return;
 const H=W<480?230:272,l=W<420?67:82,r=W-34,t=25,b=H-32,blue='var(--viz-series-1)',orange='var(--viz-series-2)',ink='var(--foreground)',soft='var(--muted-foreground)';
 svg.setAttribute('height',H);let out=[],lo,hi,low,high,name,axis,paint;
 const X=x=>l+(x-lo)/(hi-lo)*(r-l),Y=y=>b-(y-low)/(high-low)*(b-t);
 const ceiling=Number(el('ymax').value)||1200;
 el('scale').hidden=view==='fit';
 const above=p.L>ceiling;
 put('outside',above?'↑ Loss '+fmt(p.L)+' exceeds the axis limit.':'');
 function line(x,y,u,v,c=soft,width=1,d='',opacity=1){out.push('<line x1="'+x+'" y1="'+y+'" x2="'+u+'" y2="'+v+'" stroke="'+c+'" stroke-width="'+width+'" stroke-dasharray="'+(d||'none')+'" opacity="'+opacity+'"/>')}
 function dot(x,y,col,size=5){out.push('<circle cx="'+X(x)+'" cy="'+Y(y)+'" r="'+size+'" fill="'+col+'"/>')}
 function label(x,y,s,a='middle'){out.push('<text x="'+x+'" y="'+y+'" text-anchor="'+a+'" fill="'+soft+'">'+s+'</text>')}
 function path(arr){out.push('<polyline points="'+arr.map(([x,y])=>X(x)+','+Y(y)).join(' ')+'" fill="none" stroke="'+blue+'" stroke-width="2.5"/>')}
 if(view==='fit'){
 const xs=C.rows.map(q=>q[0]);lo=Math.min(...xs);hi=Math.max(...xs);const gap=(hi-lo||1)*.12;lo-=gap;hi+=gap;
 const f=x=>p.b+p.w*x,ys=C.rows.map(q=>q[1]);
 const bottom=Math.min(...ys),top=Math.max(...ys),margin=(top-bottom||1)*1.5;
 low=bottom-margin;high=top+margin;
 name='Temperature (°C)';axis='t';put('key','Solid line: current fit');
 const off=Math.min(f(lo),f(hi))<low||Math.max(f(lo),f(hi))>high;
 put('tip',off?'Part of the fit is outside the temperature range.':'● Observations · dashed lines: residuals');
 paint=()=>{
   let a=lo,z=hi;
   if(p.w){a=Math.max(lo,((p.w>0?low:high)-p.b)/p.w);z=Math.min(hi,((p.w>0?high:low)-p.b)/p.w)}
   if(a<=z&&(p.w||!off))path([[a,f(a)],[z,f(z)]]);
   for(const [x,y] of C.rows){line(X(x),Y(y),X(x),Y(Math.max(low,Math.min(high,f(x)))),orange,1.5,'4 3');dot(x,y,orange,4)}
 }
 }else if(view==='L'){
 name='Mean squared error';axis='Step n';lo=0;hi=Math.max(8,n);low=0;high=ceiling;
 put('key','Initial loss '+fmt(seq[0].L));put('tip',above?'↑ Current loss above range':'● Current loss '+fmt(p.L));
 paint=()=>{
   // Stop each visible segment at the boundary instead of flattening the loss.
   const stride=Math.max(1,Math.floor(n/W));
   for(let j=0;j<n;j+=stride){
     const k=Math.min(n,j+stride),a=seq[j].L,z=seq[k].L;
     if(a>high&&z>high)continue;
     const cross=a===z?j:j+(k-j)*(high-a)/(z-a);
     line(X(a>high?cross:j),Y(Math.min(a,high)),X(z>high?cross:k),Y(Math.min(z,high)),blue,2.5);
   }
   if(!above)dot(n,p.L,orange);
 }
 }else{
 const w=view==='w',x=p[view],g=w?p.gw:p.gb,A=w?C.a:1,m=A?x-g/(2*A):x;
 const f=u=>w?loss(u,p.b):loss(p.w,u);
 low=0;high=ceiling;
 // The visible slice depends on the chosen scale and curvature, never on the step size.
 const span=A?Math.max(Math.sqrt(high/A),Math.abs(m)*1e-12):Math.max(1,Math.abs(x)*1.2);
 lo=m-span;hi=m+span;
 name='MSE · '+(w?'b = '+fmt(p.b):'w = '+fmt(p.w));axis=view;
 put('key',(above?'↑ Current point above range':'● Current point')+' · '+(A?'Minimum along this slice at '+view+' = '+fmt(m):'Flat slice'));
 put('tip',above?'':'Dashed line: tangent');
 paint=()=>{
   const floor=f(m);
   if(floor<=high){
     const half=A?Math.sqrt((high-floor)/A):span;
     path(Array.from({length:121},(_,j)=>{const u=m+half*(j/60-1);return [u,f(u)]}));
   }
   if(above)return;
   let a=lo,z=hi;
   if(g){a=Math.max(lo,x+((g>0?low:high)-p.L)/g);z=Math.min(hi,x+((g>0?high:low)-p.L)/g)}
   line(X(a),Y(p.L+g*(a-x)),X(z),Y(p.L+g*(z-x)),orange,2,'6 4');
   line(X(x),Y(p.L),X(x),b,soft,1,'3 4');dot(x,p.L,blue,5.5)
 }
 }
 const tick=x=>Math.abs(x)<1e-13?'0':Math.abs(x)>=1e4||Math.abs(x)<.001?x.toExponential(1):String(+x.toPrecision(4));
 label(l,15,name,'start');label(r,15,axis,'end');
 for(let i=0;i<=4;i++){const v=low+(high-low)*i/4;line(l,Y(v),r,Y(v),soft,1,'',.2);label(l-8,Y(v)+4,tick(v),'end')}
 const count=W<430?2:4;for(let i=0;i<=count;i++){let x=lo+(hi-lo)*i/count;if(view==='L')x=Math.round(x);label(X(x),b+21,view==='L'?x:tick(x))}
 paint();svg.innerHTML=out.join('')
}
function play(){
 if(timer){pause();return}
 if(!valid)return;
 if(end&&n===seq.length-1)seek(0);
 if(end&&seq.length===1)return;
 const speed=+el('speed').value;
 timer=setInterval(()=>{seek(n+Math.max(1,Math.round(speed/25)));},Math.max(40,1000/speed));draw()
}
for(const k of keys){
 const t=el(k);
 t.oninput=()=>{
 if(k==='speed'){if(timer){pause();play()}return}
 if(k==='time'&&valid&&Number.isFinite(val(t.value))){C.time=val(t.value);draw();return}
 if(k==='mode'&&t.value!=='both'&&['b','w'].includes(view))view=t.value;
 reset(['rule','eps','limit','time'].includes(k)?n:0)
 };
}
for(const k of ['w','b']){
 const s=el(k+'s');s.oninput=()=>{el(k+'0').value=String(+Number(s.value).toFixed(4));reset()};
}
views.forEach(t=>t.onclick=()=>{view=t.dataset.v;draw();});
presets.forEach(t=>t.onclick=()=>{el('eta').value=t.textContent;reset();});
el('play').onclick=play;
for(const [id,step] of [['once',1],['back',-1],['zero',0]])el(id).onclick=()=>{pause();seek(step?n+step:0);};
el('nslider').oninput=e=>{pause();seek(+e.target.value)};
function restore(state){
 const st=state?.modelContent,config=st?.config||defaults;
 for(const k of keys)el(k).value=typeof config[k]==='string'?config[k]:defaults[k];
 view=views.some(t=>t.dataset.v===st?.view)?st.view:'w';
 reset(Number.isInteger(st?.n)?Math.min(100000,Math.max(0,st.n)):0)
}
el('reset').onclick=()=>{restore(null);};

restore(null);new ResizeObserver(draw).observe(svg);
})();
</script>
<noscript>Enable JavaScript to use this interactive figure.</noscript>
</div>

### 4.4 Updating the intercept and slope together

Evaluate both partial derivatives before updating either parameter.

$$
\begin{aligned}
\frac{\partial L}{\partial b}&=\frac23(e_1+e_2+e_3),\\
\frac{\partial L}{\partial w}&=\frac23(10e_1+14e_2+16e_3).
\end{aligned}
$$

For $$b_0=w_0=0$$ and $$\eta=0.003$$,

$$
(b_1,w_1)=(0,0)-0.003\left(-\frac{40}{3},-\frac{592}{3}\right)=(0.04,0.592).
$$

## 5. Learning rates and convergence

### 5.1 A geometric progression

Fix $$b=-100/7$$. The slope error is $$d_n=w_n-w^*$$, where $$w^*=11/7$$.

$$
\begin{aligned}
w_{n+1}&=w_n-368\eta\,d_n,\\
w_{n+1}-w^*&=(w_n-w^*)-368\eta\,d_n,\\
d_{n+1}&=(1-368\eta)d_n.
\end{aligned}
$$

With a fixed learning rate, each update multiplies the error by $$q=1-368\eta$$.

$$
d_1=q\,d_0,\qquad d_2=q^2d_0,\qquad
d_n=q^nd_0\quad(n\ge1).
$$

In Example 4.1, $$q=1/2$$ halves the slope error at every step.

**Convergence condition** for this fixed intercept and any initial slope

$$
|q|<1\iff -1<1-368\eta<1\iff\boxed{0<\eta<\frac1{184}}.
$$

### 5.2 Convergence and divergence

Start at $$w_0=18/7$$. A negative $$q$$ makes the slope cross the optimum at each step.

| Learning rate η | Factor q | Behavior |
| ---: | ---: | --- |
| 1/736 | 0.5 | Monotone convergence |
| 1/368 | 0 | Convergence in one step |
| 3/736 | −0.5 | Damped oscillation |
| 1/184 | −1 | Persistent oscillation |
| 9/1472 | −1.25 | Oscillatory divergence |

$$
L_n=L(w_n)=\frac67+184\left(w_n-\frac{11}{7}\right)^2
=\frac67+184d_n^2.
$$

Squaring the error gives identical loss histories for $$q=1/2$$ and $$q=-1/2$$.

**Figure 2.** In **Loss history**, fix the axis at **0 – 8,000**. Compare **1/184** (8/1472) with **9/1472**.

<div class="ph-experiment" markdown="0" role="group" aria-label="Stopping criteria">
<div id="ph-stop" lang="en" class="tabular-nums">
<style>
#ph-stop {display:grid;gap:13px;min-width:0;color:var(--foreground)}
#ph-stop svg {width:100%;display:block;font-size:12px}
#ph-stop .details {display:flex;gap:6px 20px;flex-wrap:wrap}
#ph-stop .details span {white-space:normal}
#ph-stop .calculation {background:#e4eef7;padding:10px 12px;border-radius:6px;line-height:1.65}
#ph-stop .calculation strong {display:block;color:var(--viz-series-1)}
#ph-stop .axis {display:flex;align-items:center;justify-content:space-between}
</style>
<div class="viz-row" role="group" aria-label="View"><button type="button" class="btn" data-view>Loss curve L(w)</button><button type="button" class="btn" data-view>Loss history</button></div>
<div class="viz-row" role="group" aria-label="Learning rate"><span>Learning rate η</span>
<button type="button" class="btn" data-rate>1/736</button><button type="button" class="btn" data-rate>1/368</button><button type="button" class="btn" data-rate>3/736</button><button type="button" class="btn" data-rate>1/184</button><button type="button" class="btn" data-rate>9/1472</button></div>
<div class="viz-row" role="group" aria-label="Stopping criterion"><span>Stopping criterion</span>
<button class="btn" type="button" data-test>Loss ≤ 1</button><button class="btn" type="button" data-test>Absolute loss change ≤ 1</button></div>
<div id="stop-scale">
<div class="viz-row text-small">
<label for="stop-ymax">Fixed loss axis</label>
<select class="form-select loss-range" id="stop-ymax">
<option value="4">0 – 4</option><option value="240">0 – 240</option><option value="1200" selected>0 – 1,200</option><option value="8000">0 – 8,000</option><option value="100000">0 – 100,000</option><option value="1000000">0 – 1,000,000</option>
</select>
<span class="range-note" id="stop-outside" role="status"></span>
</div></div>
<svg role="img" aria-label="Training loss and the first step satisfying the stopping criterion"></svg>
<div class="calculation" aria-live="polite" aria-atomic="true">
<span id="stop-w"></span>
<strong id="stop-l"></strong>
<div class="details"><span id="stop-d"></span><span id="stop-dw"></span></div>
<div class="details"><span id="stop-g"></span><span id="stop-h"></span></div>
</div>
<strong id="stop-state" role="status"></strong>
<label class="form-label" for="stop-n"><span class="axis"><span>Iteration</span><span id="stop-num"></span></span><input class="form-range" type="range" id="stop-n" min="0" max="8" step="1" value="0"></label>
<div class="viz-row"><button type="button" class="btn" id="stop-start">Restart</button><button type="button" id="stop-next" class="btn">Step</button><button type="button" id="stop-run" class="btn btn-primary">Run to stop</button></div>
</div>
<script>
(()=>{
const root=document.getElementById('ph-stop'),get=k=>root.querySelector('#stop-'+k);
const svg=root.querySelector('svg'),slider=get('n'),rates=[1/736,1/368,3/736,1/184,9/1472];
let view=0,rate=3,test=0,n=0,run=null;
const groups=['view','rate','test'].map(k=>Array.from(root.querySelectorAll('[data-'+k+']')));
function simulate(){
 const points=[];let error=1;
 for(let i=0;i<=8;i++){
  const w=11/7+error,L=184*error**2+6/7,d=i?Math.abs(L-points[i-1].L):null,stop=test?i>0&&d<=1:L<=1;
  points.push({w,error,L,d,stop});
  if(stop)break;
  error*=1-368*rates[rate];
 }
 return points;
}
const fmt=x=>String(Number(x.toFixed(4))).replace('-','−');
function draw(){
 const arr=simulate(),end=arr.length-1;
 n=Math.min(n,end);slider.max=end;slider.value=n;
 const p=arr[n];
 groups.forEach((g,k)=>g.forEach((el,i)=>el.setAttribute('aria-pressed',String([view,rate,test][k]===i))));
 get('num').textContent='Step '+n+'';
 get('state').textContent=p.stop?(p.L>1?'Stopped with loss above 1':'Stopping criterion met'):(n===end?'Criterion unmet after 8 steps':n?'In progress':'Start');
 const q=1-368*rates[rate],errorText=String(p.error).replace('-','−');
 const sub=String.fromCharCode(0x2080+n);
 get('w').textContent='q = '+fmt(q)+'  ·  w'+sub+' ≈ '+fmt(p.w)+'  ·  w'+sub+' − 11/7 = '+errorText;
 get('l').textContent='L(w'+sub+') = 6/7 + 184 × ('+errorText+')² ≈ '+fmt(p.L);
 get('d').textContent='|ΔL| = '+(p.d===null?'—':fmt(p.d));
 get('dw').textContent='|Δw| = '+(n?fmt(Math.abs(p.error-arr[n-1].error)):'—');
 get('g').textContent='L′(w'+sub+') = '+fmt(368*p.error);
 get('h').textContent='h'+sub+'(13) ≈ '+fmt(43/7+13*p.error)+' °C';
 get('next').disabled=n===end;
 get('run').textContent=run?'Pause':n===end?'Replay':'Run to stop';
 const W=Math.floor(svg.getBoundingClientRect().width);if(W<1)return;
 const H=W<500?260:290,l=52,r=W-20,t=32,b=H-42;
 svg.setAttribute('height',H);
 const ymax=Number(get('ymax').value)||1200;
 const span=Math.sqrt((ymax-6/7)/184);
 get('outside').textContent=p.L>ymax?'↑ Loss '+fmt(p.L)+' exceeds the axis limit.':'';
 const X=v=>l+(view?v/8:.5+(v-11/7)/(2*span))*(r-l);
 const Y=y=>b-y/ymax*(b-t);
 const ink='var(--foreground)',soft='var(--muted-foreground)',blue='var(--viz-series-1)',orange='var(--viz-series-2)';
 let out=[];
 function line(x,y,u,v,c=soft,op=.22,dash='none',sw=1){
  out.push('<line x1="'+x+'" y1="'+y+'" x2="'+u+'" y2="'+v+'" stroke="'+c+'" stroke-opacity="'+op+'" stroke-width="'+sw+'" stroke-dasharray="'+dash+'"/>')
 }
 const label=(x,y,txt,anchor='middle',color=soft)=>out.push('<text x="'+x+'" y="'+y+'" fill="'+color+'" text-anchor="'+anchor+'">'+txt+'</text>');
 label(l,16,'Training loss', 'start',ink);
 label(r,16,view?'Step n':'Slope w','end',ink);
 for(let k=0;k<=4;k++){
  let v=k*ymax/4;line(l,Y(v),r,Y(v),soft,k?.22:.6);label(l-8,Y(v)+4,v>=10000?(v/1000)+'k':v,'end');
 }
 const count=W<360?2:4;
 const ticks=view?Array.from({length:9},(_,i)=>i):Array.from({length:count+1},(_,i)=>11/7+span*(2*i/count-1)*.9);
 ticks.forEach(v=>{line(X(v),t,X(v),b,soft,.12);label(X(v),b+20,view?fmt(v):fmt(+v.toFixed(2)))});
 if(!view){
   const peak=ymax;
   out.push('<path d="M '+l+' '+Y(peak)+' Q '+X(11/7)+' '+Y(12/7-peak)+' '+r+' '+Y(peak)+'" fill="none" stroke="'+blue+'" stroke-width="2.5"/>');
 }
 if(!test)line(l,Y(1),r,Y(1),orange,1,'5 4',1.6);
 // Clip the path to the plot. Never draw an out-of-range loss at the top tick.
 out.push('<defs><clipPath id="stop-bounds"><rect x="'+l+'" y="'+t+'" width="'+(r-l)+'" height="'+(b-t)+'"/></clipPath></defs>');
 const pts=arr.slice(0,n+1).map((o,i)=>[X(view?i:o.w),Y(o.L)]);
 out.push('<polyline clip-path="url(#stop-bounds)" points="'+pts.map(o=>o.join(',')).join(' ')+'" fill="none" stroke="'+(view?blue:soft)+'" stroke-width="2" stroke-dasharray="'+(view?'none':'4 4')+'"/>');
 pts.forEach(([x,y],j)=>{if(arr[j].L<=ymax)out.push('<circle cx="'+x+'" cy="'+y+'" r="'+(j===n?5.5:3.4)+'" fill="'+(j===n?orange:blue)+'"/>')});
 if(p.L<=ymax){
   const [x,y]=pts[n],side=x>(l+r)/2?-1:1,ty=y<t+52?y+42:y-38;
   line(x,y,x+side*16,ty,ink,.8);
   label(x+side*20,ty+4,(p.stop?'Stop':'Step '+n),side>0?'start':'end',ink);
 }
 svg.innerHTML=out.join('');
}
function pause(){if(run)clearInterval(run);run=null}
function show(){pause();draw();}
groups.forEach((g,k)=>g.forEach((el,i)=>el.addEventListener('click',()=>{
 if(k===0)view=i;else if(k===1){rate=i;n=0}else{test=i;n=simulate().length-1}
 show()
})));
get('ymax').onchange=draw;
get('next').addEventListener('click',()=>{n++;show()});
get('start').addEventListener('click',()=>{n=0;show()});
slider.addEventListener('input',()=>{pause();n=+slider.value;draw()});

get('run').addEventListener('click',()=>{
 if(run){show();return}
 const end=simulate().length-1;if(n===end)n=0;
 run=setInterval(()=>{n++;if(n>=end){pause();}draw()},850);draw()
});
draw();
new ResizeObserver(draw).observe(svg);
})();
</script>
<noscript>Enable JavaScript to use this interactive figure.</noscript>
</div>

### 5.3 Constant loss, oscillating predictions

At $$\eta=1/184$$, $$q=-1$$ and the slope error alternates between 1 and −1.

| Step | Slope | MSE (°C²) | Prediction at 13:00 (°C) |
| ---: | ---: | ---: | ---: |
| 0 | 18/7 | 184.86 | 19.14 |
| 1 | 4/7 | 184.86 | −6.86 |
| 2 | 18/7 | 184.86 | 19.14 |

**The loss stays constant while predictions differ by $$13\times2=26$$ °C.** The second rule stops at step 1.

## 6. Local and global minima

A **local minimum** is lowest in a neighborhood. A **global minimum** is lowest over the entire domain.

$$
\begin{aligned}
G(s)&=(s^3-3s+3)^2,\\
G'(s)&=6(s^2-1)(s^3-3s+3).
\end{aligned}
$$

**A zero derivative does not guarantee a global minimum.** At the local minimum $$s=1$$, $$G'(1)=0$$, so increasing the learning rate leaves the parameter unchanged. A larger step taken earlier can cross the peak.

Start at $$s_0=2$$. Since $$G'(2)=90$$, the first update gives $$s_1=2-90\eta_0$$.

| Initial rate | First position | Outcome |
| ---: | ---: | --- |
| 1/90 | 1 | Stops at the local minimum |
| 1/45 | 0 | Stays to the right of the peak |
| 1/30 | −1 | Stops at the local maximum |
| 2/45 | −2 | Crosses the peak |

**Figure 3. Crossing the peak.** Select **2/45** and **Step** once. Switch to **1/180** and select **Run**. The parameter moves from −2 to −2.1 and converges to approximately −2.103803 as the loss approaches zero. An excessively large step can also cause divergence.

<div class="ph-experiment" markdown="0" role="group" aria-label="Crossing the peak with an adjustable learning rate">
<div id="ph-stationary" lang="en">
<style>
#ph-stationary{display:grid;grid-template-columns:minmax(0,1fr);gap:12px;min-width:0;color:var(--foreground);font-variant-numeric:tabular-nums}
#ph-stationary .jump-metrics{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(112px,100%),1fr));gap:6px 10px}
#ph-stationary .jump-metrics span{display:block;color:var(--muted-foreground);font-size:13px}
#ph-stationary .jump-metrics strong{font-size:16px;font-weight:600;white-space:nowrap}
#ph-stationary .jump-controls{display:grid;grid-template-columns:repeat(auto-fit,minmax(min(210px,100%),1fr));gap:6px 20px;align-items:end}
#ph-stationary .jump-controls>div{min-width:0;display:grid;gap:3px}
#ph-stationary .jump-name{display:flex;align-items:center;justify-content:space-between;gap:6px;min-height:38px}
#ph-stationary .jump-field{width:6.4em;max-width:48%}
#ph-stationary .jump-accent{color:var(--viz-series-2)}
#ph-stationary svg{display:block;width:100%;font:12px system-ui,sans-serif;touch-action:pan-y;user-select:none;-webkit-user-select:none}
#ph-stationary .jump-note{display:flex;align-items:baseline;flex-wrap:wrap;gap:4px 14px}
#ph-stationary .jump-next{font-weight:600}
#ph-stationary .jump-presets{display:flex;flex-wrap:wrap;gap:6px;align-items:center}
#ph-stationary .jump-actions{display:flex;flex-wrap:wrap;gap:8px;align-items:center}
#ph-stationary .jump-actions button{flex:1 0 auto}
</style>
<div class="jump-metrics">
  <div><span>Step</span><strong id="jump-n"></strong></div>
  <div><span>Position s</span><strong id="jump-s" class="jump-accent"></strong></div>
  <div><span>Loss G(s)</span><strong id="jump-loss"></strong></div>
  <div><span>Derivative G′(s)</span><strong id="jump-grad"></strong></div>
</div>
<svg class="cursor-interaction" height="305" role="img" aria-label="Drag along the loss curve to set the initial position. The inset magnifies the left minimum."></svg>
<div class="jump-note text-small" aria-live="polite" aria-atomic="true">
  <span class="jump-next" id="jump-next"></span><span class="jump-accent" id="jump-state"></span>
</div>
<div class="jump-controls">
  <div>
    <div class="jump-name"><label for="jump-start">Initial position s₀</label><strong id="jump-start-value"></strong></div>
    <input class="form-range" type="range" min="-2.5" max="2" step="0.01" id="jump-start" value="2">
  </div>
  <div>
    <div class="jump-name"><label for="jump-rate">Learning rate η</label><div class="jump-field"><input type="text" id="jump-eta" class="form-control" value="2/45" spellcheck="false" autocomplete="off" aria-label="Learning rate as a decimal or fraction"></div></div>
    <input type="range" class="form-range" id="jump-rate" min="0.000001" max="0.1" step="0.000001" value="0.044444">
  </div>
</div>
<div class="jump-presets" role="group" aria-label="Learning rate presets">
  <span class="text-small">η</span>
  <button class="btn" type="button" id="jump-small">1/180</button>
  <button class="btn" type="button" id="jump-local">1/90</button>
  <button class="btn" type="button" id="jump-mid">1/45</button>
  <button class="btn" type="button" id="jump-peak">1/30</button>
  <button class="btn" type="button" id="jump-big">2/45</button>
</div>
<div class="jump-actions">
  <button type="button" class="btn btn-primary" id="jump-step">Step</button>
  <button type="button" class="btn" id="jump-run">Run</button>
  <button type="button" class="btn" id="jump-back">Back</button>
  <button type="button" class="btn" id="jump-reset">Restart</button>
</div>
</div>
<script>
(() => {
  const root=document.getElementById('ph-stationary');
  const svg=root.querySelector('svg');
  const ui=k=>root.querySelector('#jump-'+k);
  const g=s=>s*s*s-3*s+3, loss=s=>g(s)**2, grad=s=>6*(s*s-1)*g(s);
  let lo=-3,hi=-2;
  for(let i=0;i<60;i++){
    const mid=(lo+hi)/2;
    if(g(mid)>0)hi=mid;else lo=mid;
  }
  const minimum=(lo+hi)/2;
  const ink='var(--foreground)',muted='var(--muted-foreground)',blue='var(--viz-series-1)',orange='var(--viz-series-2)';
  const presets={small:'1/180',local:'1/90',mid:'1/45',peak:'1/30',big:'2/45'};
  const maxSteps=240, xMin=-2.58,xMax=2.15,yMax=30;
  let samples=[2], used=[], eta=2/45, rateName='2/45', valid=true;
  let timer=null, drag=null, coords=null;
  const current=()=>samples[samples.length-1];
  const clipped=(v,a,b)=>Math.max(a,Math.min(b,v));
  const inPlot=x=>x>=xMin&&x<=xMax&&loss(x)<=yMax;
  const fixed=x=>Math.abs(grad(x))<1e-11;
  function number(n,d=6){
    if(Math.abs(n)<1e-25)return '0';
    return (Math.abs(n)<1e-5||Math.abs(n)>=1e5?n.toExponential(2):String(Number(n.toFixed(d)))).replaceAll('-','−');
  }
  function parseRate(text){
    const parts=String(text).trim().split('/');
    if(!parts.length||parts.length>2||parts.some(v=>!v.trim()||!(Number(v)>0)))return NaN;
    const r=Number(parts[0])/(parts.length===2?Number(parts[1]):1);
    return r>=.000001&&r<=.1?r:NaN;
  }
  function pause(){
    if(timer!==null)clearInterval(timer);
    timer=null;
  }
  function graph(){
    const W=Math.floor(svg.getBoundingClientRect().width);
    if(!W)return;
    const narrow=W<460, H=narrow?285:310, L=30,R=W-12,T=46,B=H-47;
    svg.setAttribute('height',H);
    const X=x=>L+(x-xMin)*(R-L)/(xMax-xMin),Y=y=>B-y*(B-T)/yMax;
    coords={L,R,T,B,W,H};
    const parts=[];
    function line(x,y,x1,y1,c=muted,a=.22,d='none',w=1){
      parts.push('<line x1="'+x+'" y1="'+y+'" x2="'+x1+'" y2="'+y1+'" stroke="'+c+'" stroke-opacity="'+a+'" stroke-dasharray="'+d+'" stroke-width="'+w+'"/>');
    }
    function label(x,y,s,anchor='middle',c=muted,sz=12){
      parts.push('<text x="'+x+'" y="'+y+'" font-size="'+sz+'" text-anchor="'+anchor+'" fill="'+c+'">'+s+'</text>');
    }
    function dot(x,y,r,c,a=1){
      parts.push('<circle cx="'+x+'" cy="'+y+'" r="'+r+'" fill="'+c+'" opacity="'+a+'"/>');
    }
    function strokeCurve(a,b,x,y,max){
      let d='';
      for(let i=0;i<=480;i++){
        const s=a+(b-a)*i/480, v=loss(s);
        if(v<=max)d+=(d?'L':'M')+x(s).toFixed(2)+' '+y(v).toFixed(2)+' ';
      }
      parts.push('<path d="'+d+'" fill="none" stroke="'+blue+'" stroke-width="2.4" stroke-linejoin="round"/>');
    }
    function point(x,y){
      dot(x,y,11,orange,.16);
      dot(x,y,5.5,orange);
    }
    const s=current(),n=samples.length-1,next=s-eta*grad(s);
    const from=n?samples[n-1]:s,to=n?s:next;
    const arrowX=X(clipped(from,xMin,xMax)),arrowEnd=X(clipped(to,xMin,xMax));
    const direction=Math.sign(arrowEnd-arrowX);
    const movement=n?number(from)+' → '+number(to):valid?number(from)+' → '+number(to):'—';
    label(L,14,'G(s)','start',ink);
    label((L+R)/2,14,movement,'middle',orange);
    if((valid||n)&&Math.abs(arrowX-arrowEnd)>12){
      line(arrowX,28,arrowEnd,28,orange,.9,n?'none':'5 4',1.7);
      dot(arrowX,28,2.7,orange);
      for(const side of [-1,1])line(arrowEnd,28,arrowEnd-7*direction,28+side*4,orange,1,'none',1.7);
    }
    for(let i=0;i<=30;i+=5){
      line(L,Y(i),R,Y(i),muted,i?.15:.6);
      label(L-7,Y(i)+4,i,'end');
    }
    for(let i=-2;i<=2;i++){
      label(X(i),B+18,number(i));
      line(X(i),B,X(i),B+4,muted,.7);
    }
    label(R,H-5,'s','end',ink);
    line(X(-1),Y(25),X(-1),B,muted,.55,'3 4');
    strokeCurve(xMin,xMax,X,Y,yMax);
    for(const a of [minimum,-1,1])dot(X(a),Y(loss(a)),3.4,blue);
    label(X(-1),Y(25)-10,'Peak','middle',ink);
    label(Math.max(L+4,X(minimum)-28),H-6,'Global minimum','start',ink,narrow?11:12);
    label(X(1),H-6,'Local minimum','middle',ink,narrow?11:12);
    const trail=samples.slice(-26);
    if(inPlot(samples[0]))dot(X(samples[0]),Y(loss(samples[0])),4,orange,.5);
    for(const a of trail.slice(0,-1))if(inPlot(a))dot(X(a),Y(loss(a)),3.3,orange,.55);
    if(inPlot(s)){
      line(X(s),38,X(s),Y(loss(s)),orange,.65,'4 4');
      const m=grad(s),v=loss(s),span=Math.min(.21,4.8/(Math.abs(m)||1));
      const left=Math.max(xMin-s,-span,m>0?-v/m:m<0?(yMax-v)/m:-span);
      const right=Math.min(xMax-s,span,m<0?-v/m:m>0?(yMax-v)/m:span);
      line(X(s+left),Y(v+m*left),X(s+right),Y(v+m*right),orange,1,'none',2);
      point(X(s),Y(v));
    }
    // Magnify the same, fixed interval near the global minimum.
    const a=-2.235,b=-1.96,ix=X(.09),ir=X(1.66),it=T+26,ib=Y(14.6);
    const U=x=>ix+(ir-ix)*(x-a)/(b-a),V=y=>ib-(ib-it)*y/2.28;
    const inside=x=>x>=a&&x<=b&&loss(x)<=2.28;
    const detailX=(ix+ir)/2;
    const pad=narrow?6:12;
    parts.push('<rect x="'+(ix-pad)+'" y="'+(T-3)+'" width="'+(ir-ix+2*pad)+'" height="'+(ib+27-T)+'" rx="7" fill="var(--background,Canvas)" stroke="'+muted+'" stroke-opacity=".32"/>');
    label(detailX,T+13,'Left valley · zoom','middle',ink,narrow?11:12);
    line(ix,ib,ir,ib,muted,.6);
    line(U(minimum),it,U(minimum),ib,muted,.55,'3 4');
    strokeCurve(a,b,U,V,2.28);
    dot(U(minimum),ib,3,blue);
    for(const a of trail.slice(0,-1))if(inside(a))dot(U(a),V(loss(a)),3.5,orange,.55);
    if(inside(s))point(U(s),V(loss(s)));
    label(detailX,ib+18,'s* ≈ −2.1038','middle',muted,narrow?11:12);
    svg.innerHTML=parts.join('');
  }
  function show(){
    const s=current(),n=samples.length-1,v=loss(s),m=grad(s),next=s-eta*m;
    const cross=n>0&&samples[n-1]>-1&&s<-1;
    const stop=!valid||!inPlot(s)||fixed(s)||n>=maxSteps;
    if(stop)pause();
    for(const [k,val] of Object.entries({n,s,eta,loss:v,grad:m}))root.dataset[k]=String(val);
    ui('n').textContent=String(n);
    ui('s').textContent=number(s);
    ui('loss').textContent=number(v);
    ui('grad').textContent=number(m);
    ui('start-value').textContent=number(samples[0],5);
    ui('next').textContent=!valid||!inPlot(s)?'':fixed(s)?'s → '+number(s):'Next s ≈ '+number(next);
    let msg='';
    if(!valid)msg='Enter a positive rate from 0.000001 to 0.1.';
    else if(!inPlot(s))msg='Outside the plot. Step back and lower η.';
    else if(fixed(s))msg=Math.abs(s-minimum)<1e-6?'Global minimum':Math.abs(s-1)<1e-6?'Local minimum · zero derivative':'Local maximum · zero derivative';
    else if(n>=maxSteps)msg='Step limit reached';
    else if(cross)msg=eta>=.01?'Peak crossed. Lower η before continuing.':'Peak crossed. Continue with the smaller rate.';
    else if(!inPlot(next))msg='Next step leaves the plot.';
    else if(loss(next)>v+1e-12)msg='Next step increases the loss.';
    else if(n===0)msg='Drag the curve or adjust s₀.';
    else msg='Last η = '+used[n-1];
    ui('state').textContent=msg;
    ui('step').disabled=stop;
    ui('run').disabled=stop;
    ui('run').textContent=timer===null?'Run':'Pause';
    ui('back').disabled=n===0;
    ui('eta').setAttribute('aria-invalid',String(!valid));
    for(const [k,name] of Object.entries(presets))ui(k).setAttribute('aria-pressed',String(valid&&eta===parseRate(name)));
    graph();
  }
  function rate(text,keepText=false){
    const r=parseRate(text);
    valid=Number.isFinite(r);
    if(valid){
      eta=r;rateName=String(text).trim();
      ui('rate').value=String(eta);
      if(!keepText)ui('eta').value=rateName;
    }
    show();
  }
  function start(s){
    pause();samples=[s];used=[];
    ui('start').value=String(s);
    show();
  }
  function advance(){
    const s=current();
    if(!valid||!inPlot(s)||fixed(s)||used.length>=maxSteps){pause();show();save();return}
    const next=s-eta*grad(s);
    samples.push(next);used.push(rateName);
    if(s>-1&&next<-1)pause();
    show();
    if(timer===null)save();
  }
  ui('step').onclick=()=>{pause();advance()};
  ui('run').onclick=()=>{
    if(timer!==null){pause();show();save();return}
    timer=setInterval(advance,640);
    advance();
  };
  ui('back').onclick=()=>{
    pause();
    if(used.length){samples.pop();used.pop()}
    show();save();
  };
  ui('reset').onclick=()=>{start(samples[0]);save()};
  ui('start').oninput=()=>start(Number(ui('start').value));
  ui('start').onchange=()=>save();
  ui('rate').oninput=()=>rate(ui('rate').value);
  ui('rate').onchange=()=>save();
  ui('eta').onfocus=()=>{if(timer!==null){pause();show();save()}};
  ui('eta').oninput=()=>rate(ui('eta').value,true);
  ui('eta').onchange=()=>save();
  for(const [k,name] of Object.entries(presets))ui(k).onclick=()=>{rate(name);save()};
  function place(e){
    const x=e.clientX-svg.getBoundingClientRect().left;
    const a=xMin+(x-coords.L)*(xMax-xMin)/(coords.R-coords.L);
    const snap=[minimum,-2,-1,0,1,2].find(t=>Math.abs(a-t)<.028);
    start(snap===undefined?clipped(Math.round(100*a)/100,-2.5,2):snap);
  }
  svg.addEventListener('pointerdown',e=>{
    if(!coords||e.button!==0||e.isPrimary===false)return;
    const y=e.clientY-svg.getBoundingClientRect().top;
    if(y<coords.T-6||y>coords.B+25)return;
    drag=e.pointerId;svg.setPointerCapture?.(drag);place(e);
  });
  svg.addEventListener('pointermove',e=>{if(drag!==null&&e.pointerId===drag)place(e)});
  function finish(e){if(drag!==null&&drag===e.pointerId){drag=null;save()}}
  for(const k of ['pointerup','pointercancel','lostpointercapture'])svg.addEventListener(k,finish);
  function save(){}
  ui('eta').value=rateName;
  ui('rate').value=String(eta);
  start(2);
  new ResizeObserver(graph).observe(svg);
})();
</script>
<noscript>Enable JavaScript to use this interactive figure.</noscript>
</div>

## 7. Further reading

[Google · Gradient descent for linear regression](https://developers.google.com/machine-learning/crash-course/linear-regression/gradient-descent)

[Dive into Deep Learning · Landscapes and Gradient Descent](https://d2l.ai/chapter_optimization/gd.html)

[Google Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course)
