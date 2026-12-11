---
theme: default
title: 'Design Patterns: Retire, Retain, Replace'
titleTemplate: '%s · C# & Wolverine'
highlighter: shiki
lineNumbers: false
transition: fade-out
layout: cover
background: '#0F1117'
class: 'text-left'
colorSchema: dark
fonts:
  sans: 'Inter'
  mono: 'JetBrains Mono'
---

<div class="font-mono text-xs tracking-widest uppercase text-amber-500 mb-5">
// C# 15 · .NET 11 · Wolverine 7.0
</div>

# Design Patterns:
# Retire, Retain, Replace

<p class="text-slate-400 mt-3 text-lg leading-relaxed">
Which patterns have aged out, which remain essential,<br>
and what Wolverine absorbs from your codebase
</p>

<style>
h1 { color: #E8E9F0 !important; border: none !important; letter-spacing: -0.03em; line-height: 1.15 !important; }
</style>

---
layout: section
background: '#1A1F2E'
class: 'text-white'
---

<div class="font-mono text-sm tracking-widest uppercase text-amber-500 mb-3">Prologue</div>

# The Dark Days of the 90s
## Why the Gang of Four and SOLID were born

---

# The World Before Patterns

<v-clicks>

- **The hardware:** 486 processors. 8–16 MB RAM. Hard drives measured in megabytes.
- **The languages:** C++ ruled. No generics. No lambdas. No garbage collection. Header files that caused 45-minute recompiles.
- **The process:** Waterfall. 18-month release cycles. QA gates that lasted weeks.
- **The deployment:** Floppy disks. CD-ROMs. Physical servers you had to drive to.

</v-clicks>

<v-click>
<div class="mt-6 bg-red-50 border-l-4 border-red-500 rounded-r px-5 py-4 text-base text-red-900">
Every change was expensive.<br>
Every mistake was costly.<br>
<strong>Wrong code could kill a release.</strong>
</div>
</v-click>

---

# The Compilation Wall

In 1994, changing a single header file could trigger:

<div class="grid grid-cols-2 gap-8 items-start">
<div>
<v-clicks>

- Full project recompilation — 45 minutes to 2 hours
- The entire team blocked waiting for the build
- No background compilation. No incremental builds.
- A coffee break became a lunch break became a "go home early"

</v-clicks>
</div>
<div class="flex items-center justify-center">
<img 
  src="https://imgs.xkcd.com/comics/compiling.png" 
  class="max-h-[250px] w-auto rounded shadow-lg" 
  alt="xkcd: Compiling">
</div>
</div>

<v-click>
<div class="mt-6 bg-slate-800 text-slate-200 rounded-lg px-5 py-4 font-mono text-sm">
"The build server was a shared resource.<br>
You queued your build. You waited your turn.<br>
You prayed it compiled the first time."
<span class="text-slate-400 text-xs mt-2 block">— Veteran developer, recalling Visual C++ 4.0</span>
</div>
</v-click>

---

# The Deployment Ice Age

| What we have now | What they had then |
|---|---|
| `git push` → deployed | Shelf the binaries → QA → staging → production |
| Rollback in seconds | Reinstall from CD-ROM |
| Feature flags | Recompile, repackage, redistribute |
| Canary deployments | Big bang releases to the entire user base |
| Hotfixes in minutes | Emergency patch → burn new discs → overnight it |

<v-click>
<div class="mt-6 bg-amber-50 border-l-4 border-amber-500 rounded-r px-4 py-3 text-sm text-amber-900">
<strong>The forcing function:</strong> When deployment costs weeks,<br>
you build systems that absorb change without redeploying.
</div>
</v-click>

---

# Why Patterns Emerged: Survival, Not Elegance

The Gang of Four weren't academics inventing abstractions.<br>
They were practitioners documenting what worked under constraints we've forgotten:

<v-clicks>

- **Open/Closed Principle** — because changing existing code risked breaking it, and recompiling took hours
- **Strategy Pattern** — because C++ had no lambdas, and `function pointers` were unsafe
- **Builder Pattern** — because constructors couldn't have named parameters, and 12-arg constructors were unreadable
- **Singleton** — because global state was the only way to share resources without passing everything down the call stack

</v-clicks>

<v-click>
<div class="mt-5 bg-slate-100 rounded-lg px-4 py-3 text-sm text-slate-600 italic">
These weren't theoretical ideals.<br>
They were <strong>survival mechanisms</strong> for hostile environments.
</div>
</v-click>

---

# SOLID's Hidden Assumption

Robert Martin formulated SOLID between 1995–2000.<br>
Every principle addressed one specific, painful cost:

| Principle | The pain it addressed |
|---|---|
| **SRP** | Classes that do too much break too often |
| **OCP** | Modify code → recompile everything → blocked team |
| **LSP** | Inheritance hierarchies that broke at runtime |
| **ISP** | Fat interfaces forced recompilation of unrelated code |
| **DIP** | Concrete dependencies meant hardcoded, inflexible code |

<style>
table { font-size: 0.8rem; }
</style>

<v-click>
<div class="mt-5 bg-red-50 border-l-4 border-red-400 rounded-r px-4 py-3 text-sm text-red-800">
SOLID assumed: <strong>change is expensive.</strong><br>
When change becomes cheap, the calculus shifts.
</div>
</v-click>

---

# The Question That Changes Everything

<div class="bg-slate-800 text-slate-100 rounded-lg px-8 py-6 my-6 text-center">
<p class="text-2xl font-light leading-relaxed mb-4">
What if recompilation took 2 seconds,<br>not 2 hours?
</p>
<p class="text-slate-400 text-lg">
What if deployment was `git push`?<br>
What if you could change production in minutes?
</p>
</div>

<v-clicks>

- Would you still design for extensibility over simplicity?
- Would you still build abstraction layers to avoid touching code?
- Would you still pay the indirection tax for problems that vanished?

</v-clicks>

<v-click>
<div class="mt-5 bg-amber-50 border-l-4 border-amber-500 rounded-r px-4 py-3 text-amber-900">
The patterns didn't become wrong.<br>
<strong>The constraints that made them necessary — disappeared.</strong>
</div>
</v-click>

---

# The Diagnostic Question

Before evaluating any pattern, ask one question:

<div class="bg-amber-50 border-l-4 border-amber-500 rounded-r-lg px-5 py-4 my-6 text-xl italic text-amber-900">
"What specific problem did this solve — and does that problem still exist?"
</div>

Patterns don't become wrong. Their forcing functions disappear.

<v-clicks>

- **Slow compilation** → language workarounds become obsolete
- **Expensive deployment** → process-safety patterns become obsolete
- **Missing language features** → structural ceremony becomes obsolete
- **Single-machine assumption** → a whole new set is still very much needed

</v-clicks>

---

# Complexity Is the Common Thread

The pattern authors did not always say it this way, but the deeper job is the same:<br>
manage complexity without creating more of it.

<div class="grid grid-cols-2 gap-8 items-center mt-6">
<div class="flex flex-col items-center justify-center">
<img
  src="https://grugbrain.dev/grug.png"
  class="max-h-[220px] w-auto"
  alt="The Grug Brained Developer"
>
<a href="https://grugbrain.dev/" class="text-xs text-slate-500 mt-3">The Grug Brained Developer</a>
</div>
<div class="space-y-4">
<div class="bg-slate-800 border-l-4 border-amber-500 rounded-r-lg px-5 py-4 text-xl text-slate-100">
Complexity very, very bad.
</div>
<div class="text-base leading-relaxed text-slate-300">
<strong class="text-slate-100">Patterns earn their keep</strong> when they make a hard system easier to change, reason about, or operate.
</div>
<div class="text-sm leading-relaxed text-slate-400">
So the test is not “is this a known pattern?”<br>
It is “does this reduce complexity at the boundary that matters?”
</div>
</div>
</div>

---

# Three Mechanisms of Expiry

| Mechanism | What it killed | Example |
|---|---|---|
| **Language features** | Patterns compensating for missing syntax | Strategy → `Func<T,R>` |
| **Framework absorption** | Patterns the runtime does better | Singleton → DI container |
| **Deployment shift** | Practices tied to expensive change cycles | OCP → redeploy in minutes |

<v-click>
<div class="mt-6 bg-slate-100 rounded-lg px-4 py-3 text-sm text-slate-600">
The patterns that survive solve <strong>domain</strong> or <strong>structural</strong> problems —<br>
not language limitations or deployment economics.
</div>
</v-click>

---

# The Pattern Decision Matrix

<div class="text-sm text-slate-500 mb-5">A reusable mental model for evaluating any pattern — not just the ones on these slides.</div>

<div class="grid grid-cols-2 gap-3" style="height:65%">
<div class="rounded-xl p-4 border-2 border-red-200 bg-red-50 flex flex-col">
<div class="font-mono text-xs font-bold text-red-600 uppercase tracking-widest">Retire</div>
<div class="text-xs text-red-400 mb-2">Language limitation · forcing function gone</div>
<div class="text-sm text-red-900 flex-1">The language now does this natively. Delete the pattern.</div>
<div class="mt-3 font-mono text-xs text-red-500">Strategy · Builder · Visitor · Null Object</div>
</div>

<div class="rounded-xl p-4 border-2 border-blue-200 bg-blue-50 flex flex-col">
<div class="font-mono text-xs font-bold text-blue-600 uppercase tracking-widest">Replace</div>
<div class="text-xs text-blue-400 mb-2">Language limitation · better idiom exists</div>
<div class="text-sm text-blue-900 flex-1">Intent is valid; expression changes. Write the idiom, not the ceremony.</div>
<div class="mt-3 font-mono text-xs text-blue-500">IStrategy → Func&lt;T&gt; · IVisitor → switch · IBuilder → record with</div>
</div>

<div class="rounded-xl p-4 border-2 border-amber-200 bg-amber-50 flex flex-col">
<div class="font-mono text-xs font-bold text-amber-600 uppercase tracking-widest">Absorb</div>
<div class="text-xs text-amber-400 mb-2">Infrastructure concern · framework handles it</div>
<div class="text-sm text-amber-900 flex-1">The framework or runtime provides this. Rolling your own duplicates it.</div>
<div class="mt-3 font-mono text-xs text-amber-500">Singleton→DI · Outbox→Wolverine · Chain→Middleware</div>
</div>

<div class="rounded-xl p-4 border-2 border-purple-200 bg-purple-50 flex flex-col">
<div class="font-mono text-xs font-bold text-purple-600 uppercase tracking-widest">Retain</div>
<div class="text-xs text-purple-400 mb-2">Domain / structural · problem persists</div>
<div class="text-sm text-purple-900 flex-1">No language or framework change removes domain complexity. Keep it.</div>
<div class="mt-3 font-mono text-xs text-purple-500">Aggregate · Value Object · Circuit Breaker · CQRS</div>
</div>
</div>

---
layout: section
background: '#1A1F2E'
class: 'text-white'
---

<div class="font-mono text-sm tracking-widest uppercase text-amber-500 mb-3">Part I</div>

# What the Language Absorbed
## GoF patterns as workarounds for C++ constraints

---

# Patterns the Language Absorbed

| Pattern | What replaced it |
|---|---|
| **Strategy** | `Func<T,R>` / `Action<T>` |
| **Visitor** | `switch` on sealed record hierarchies / **C# 15 closed hierarchies** |
| **Template Method** | Higher-order functions, `Func<T>` parameters |
| **Builder** | Named params, `required` members, `with` |
| **State** | Pattern matching on **C# 15 union types** |
| **Null Object** | `#nullable enable`, `?.`, `??` |
| **Memento** | `record` + `with`-expression |
| **Observer** | `event`, `IObservable<T>`, `IAsyncEnumerable<T>` |
| **Iterator** | `IEnumerable<T>`, `yield return` |
| **Singleton** | `services.AddSingleton<T>()` |

---
layout: two-cols-header
---

# A Concrete Example: Strategy Pattern

The pattern existed to pass behaviour as a parameter in languages without first-class functions.

::left::

<div class="h-full rounded-lg border border-slate-700 bg-slate-900 p-4">
<div class="font-mono text-xs tracking-widest uppercase text-slate-400 mb-3">Before — C# 1.0</div>

```csharp
interface ISortStrategy {
    void Sort(List<int> data);
}

class BubbleSort : ISortStrategy {
    public void Sort(List<int> data) { ... }
}

var sorter = new Sorter(new BubbleSort());
sorter.Execute(data);
