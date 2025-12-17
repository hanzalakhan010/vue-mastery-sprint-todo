# Vue Learnings

A structured reference for key Vue concepts I explored while building my Todo app.  

---

## 1. `ref`

- Creates a **reactive reference** to a value.
- Vue tracks its changes automatically.
- Access via `.value` in JavaScript; Vue unwraps it in templates.

**Example:**

```js
import { ref } from 'vue'

const todos = ref([])
const newTodo = ref('')
````

**Key Insight:**
`ref` is the building block of reactivity. Every piece of reactive data can be wrapped in `ref`.

---

## 2. `computed`

* Derives new reactive values from existing state.
* Automatically caches results until dependencies change.
* Perfect for **derived data** instead of storing duplicates.

**Example: Remaining todos**

```js
import { computed } from 'vue'

const remainingCount = computed(() =>
  todos.value.filter(t => !t.completed).length
)
```

**Key Insight:**
Never store what can be computed. Keeps state DRY (Don’t Repeat Yourself) and avoids sync bugs.

---

## 3. `watch`

* Observes reactive data and triggers side effects when it changes.
* Useful for persistence, API calls, or logging.

**Basic Watcher Example:**

```js
watch(todos, (newTodos) => {
  persist(newTodos)
}, { deep: true })
```

* `{ deep: true }` ensures Vue tracks **nested object and array changes** (not just the reference).

---

### 3.1 Debouncing in Watch

* Prevents the watcher from firing too frequently.
* Useful when state changes happen rapidly (e.g., typing, multiple mutations).

**Using `lodash` debounce:**

```bash
npm install lodash
```

```js
import { debounce } from 'lodash'

watch(
  todos,
  debounce((newTodos) => {
    localStorage.setItem('todos', JSON.stringify(newTodos))
  }, 300),
  { deep: true }
)
```

**LabGrown Debounce (Custom Implementation):**

```js
function debounce(fn, delay = 300) {
  let timeout;
  return (...args) => {
    clearTimeout(timeout)
    timeout = setTimeout(() => fn(...args), delay)
  }
}

watch(
  todos,
  debounce((newTodos) => {
    localStorage.setItem('todos', JSON.stringify(newTodos))
  }, 300),
  { deep: true }
)
```

**Key Insight:**
Debounce is purely a JS utility. Vue doesn’t provide it. It **controls side effects**, not state.

---

## 4. Best Practices Learned

1. **State Discipline:**

   * `todos` → source of truth
   * `filter` → UI state
   * `filteredTodos` → computed projection
     Keep **intent separate from consequences**.

2. **Persistence:**

   * Use `watch` to observe state changes instead of calling save manually in every mutation.
   * Keeps mutations pure and side effects centralized.

3. **Reactive Mental Model:**

   * Templates declare **what should be true**, not how to update the DOM.
   * `:` binds dynamic expressions to attributes (`:class`, `:checked`, etc.).

4. **Scalability Mindset:**

   * Computed properties and watchers allow logic to scale without cluttering templates or duplicating data.
   * Debouncing prevents performance issues on frequent updates.

---

## 5. References / Notes for Next Session

* Continue exploring:

  * `onMounted` / lifecycle hooks (for hydration from localStorage)
  * Component architecture (`TodoInput.vue`, `TodoItem.vue`, `TodoList.vue`)
  * Filters and dynamic classes in Vue templates
  * Optimizations like `watchEffect` vs `watch`

* Goal next: Make Todo app **fully persistent, modular, and scalable**.
