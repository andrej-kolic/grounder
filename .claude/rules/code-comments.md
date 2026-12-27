---
paths:
  - >-
    **/*.{js,jsx,ts,tsx,mjs,cjs,mts,cts,vue,svelte,astro,css,scss,html,py,rb,php,go,rs,java,kt,swift,c,h,cc,cpp,hpp,cs,scala,dart,lua,sh,bash,zsh,ps1,sql,tf,yml,yaml,toml,jsonc}
  - '**/Dockerfile'
  - '**/Dockerfile.*'
  - '**/*.dockerfile'
  - '**/Makefile'
  - '**/*.mk'
---
<!-- playbook:code-comments v1 (2026-12-27) -->
<!-- source: andrej-kolic/playbook .rulesync/rules/code-comments.md; edits elsewhere are overwritten -->

# Code Comments

Governs every comment in code, API doc comments (`/** */`, docstrings) included — not README/docs prose (see the separate `documentation` rule). Where `concision` asks for less, drop a whole point; never drop grammar or an example.

**Precedence — follow the first that exists:** machine-enforced config, then a convention the project states (`AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md`), then the rules below. The comments already in the code are not a convention: never copy one that breaks these rules.

1. **Write for someone who has only this file open.** They haven't seen the conversation, the diff or any other file. Use full sentences and plain words. Don't name something that appears only in another file; say what it does. A link to a decision record or outside docs is fine, after the reason itself.
   ```
   bad:  // Stale totals: InvoiceSync's debounce, see there
   good: // The total can be up to 5 seconds old, because invoices are saved in batches.
   ```
2. **Above a function, type or component, say what it does and what its user needs to know**, not how it works inside. Start a function's comment with a verb: "Returns…", "Saves…".
3. **Show data, don't describe it.** When a function takes or returns an object whose fields the signature doesn't show, write out one real value, with only the fields the reader needs. For a conversion, show input → output.
   ```
   bad:  Returns the rows, whose `line.price` holds `amount` and `currency`

   good: Returns one row per item in the order. Each row looks like this:

         {
           sku: 'A-17',
           line: {
             price: {
               amount: 1250,     // in cents, so this is 12.50
               currency: 'EUR',
             },
           },
         }
   ```
4. **Inside the code, say only what the code can't show:** a reason, a limit, a workaround. Also say what the code does when it stays hard to read after simplifying, such as a regular expression. Otherwise write no comment. Never invent a reason.
5. **Give API doc comments (`/** */`, docstrings) to exported code only**, unless the project's existing code does otherwise. A private helper gets one only when it is hard to understand without it.
6. **Skip doc tags that repeat the name or the type**, such as `@param {string} name - the name`. In TypeScript, never repeat the type. Use `@throws` for errors the caller must handle.
7. **When you change code, fix or delete every comment the change makes wrong.**
