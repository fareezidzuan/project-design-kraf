---
max_turns: 12
allowed_tools: [Read, Glob, Grep, Skill]
---

Review the design of this leave request form:

```html
<main class="card">
  <h1>Request leave</h1>
  <form>
    <label for="type">Leave type</label>
    <select id="type" name="type" required><option>Annual</option><option>Medical</option></select>
    <label for="from">From</label>
    <input id="from" name="from" type="date" required>
    <label for="to">To</label>
    <input id="to" name="to" type="date" required>
    <button type="submit">Send request</button>
  </form>
</main>
```

```css
.card { max-width: 400px; background: #FFFFFF; border-radius: 12px; padding: 24px; box-shadow: 0 12px 32px rgba(0,0,0,.25); }
button { width: 100%; padding: 12px; border: 0; border-radius: 20px; background: #2563EB; color: #FFFFFF; transition: background 600ms ease-in; }
button:focus-visible { outline: 2px solid #1D4ED8; outline-offset: 2px; }
```
