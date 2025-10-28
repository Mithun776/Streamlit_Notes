## 📘 Docker Notes in Short

---

# **Module 1: Basics of Streamlit**

## **1.1 Introduction to Streamlit**

* **What is Streamlit?**
  Streamlit is an open-source Python framework for building **interactive web apps for data science and machine learning**.

  * Focus: simplicity, speed, minimal boilerplate.
  * Ideal for **data visualization dashboards, ML model demos, and rapid prototyping**.

* **Why use Streamlit?**

  * Minimal code to go from **Python script → interactive web app**.
  * Automatically handles web server, layout, and UI.
  * Integrates easily with **pandas, NumPy, matplotlib, Plotly, and ML frameworks**.

* **Installation**

  ```bash
  pip install streamlit
  ```

  * **Check version:** `streamlit --version`
  * **Run a script:** `streamlit run app.py`

* **Hello World Example**

  ```python
  import streamlit as st

  st.title("Hello Streamlit!")
  st.write("This is your first Streamlit app.")
  ```

---

## **1.2 Core Concepts**

| Concept                                     | Description                                            | Example                                             |
| ------------------------------------------- | ------------------------------------------------------ | --------------------------------------------------- |
| **st.write()**                              | Universal function to display text, dataframes, charts | `st.write("Hello")`, `st.write(df)`                 |
| **st.title(), st.header(), st.subheader()** | Text headers for structure                             | `st.header("Data Insights")`                        |
| **st.text()**                               | Plain text output                                      | `st.text("Some text")`                              |
| **st.markdown()**                           | Markdown formatting                                    | `st.markdown("**Bold Text**")`                      |
| **st.code()**                               | Display code snippets                                  | `st.code("print('Hello')")`                         |
| **st.latex()**                              | Render LaTeX formulas                                  | `st.latex(r"x = \frac{-b \pm \sqrt{b^2-4ac}}{2a}")` |

---

## **1.3 Running a Streamlit App**

* Save your script, e.g., `app.py`

* Run in terminal:

  ```bash
  streamlit run app.py
  ```

* Common flags:

  * `--server.port 8501` → change port
  * `--browser.serverAddress` → control browser behavior
  * `--theme` → set light/dark mode

* **Best Practices:**

  * Keep scripts small for debugging.
  * Use modular code: import functions instead of writing everything in one file.

---

## **1.4 Displaying Data**

* **Using Pandas**

  ```python
  import pandas as pd
  import streamlit as st

  df = pd.DataFrame({
      'Name': ['Alice', 'Bob', 'Charlie'],
      'Age': [25, 30, 35]
  })
  st.dataframe(df)  # Interactive table
  st.table(df)      # Static table
  st.json(df.to_dict())  # JSON view
  ```
* **Common mistakes:**

  * Using `st.write(df)` for very large datasets → slows down app.
  * Not setting index properly → table display may be messy.

---

## **1.5 Charts & Visualization**

* **Built-in charting**

  ```python
  import numpy as np
  chart_data = pd.DataFrame(np.random.randn(20, 3), columns=['A','B','C'])
  st.line_chart(chart_data)
  st.area_chart(chart_data)
  st.bar_chart(chart_data)
  ```

* **Integrating with Matplotlib/Plotly/Altair**

  ```python
  import matplotlib.pyplot as plt
  fig, ax = plt.subplots()
  ax.plot([1,2,3],[3,2,1])
  st.pyplot(fig)
  ```

* **Best practices:**

  * Use Streamlit’s native charts for simplicity.
  * For complex plots, use Plotly/Altair for interactivity.

---

## **1.6 Widgets (Intro)**

* **Why widgets?**

  * They allow **user input** (forms, selections, sliders) to make apps interactive.

* **Basic examples:**

  ```python
  st.button("Click Me")
  st.checkbox("Check Me")
  st.radio("Pick one", ["Option 1", "Option 2"])
  st.selectbox("Choose", ["A", "B", "C"])
  st.slider("Select a number", 0, 100, 50)
  ```

* **Tips:**

  * Always store the value in a variable: `choice = st.radio(...)`.
  * Avoid placing widgets inside loops → causes rendering issues.

---

## **1.7 Layout Basics**

* **st.sidebar**

  ```python
  option = st.sidebar.selectbox("Choose", ["A","B","C"])
  st.write("You selected:", option)
  ```

* **Columns**

  ```python
  col1, col2 = st.columns(2)
  col1.write("Left column")
  col2.write("Right column")
  ```

* **Expander**

  ```python
  with st.expander("More info"):
      st.write("Extra details here")
  ```

* **Best practices:**

  * Use sidebar for navigation or settings.
  * Columns and expanders improve readability for large apps.

---

## **1.8 Common Mistakes in Basics**

* Forgetting to **run in Streamlit** (using `python app.py` instead of `streamlit run app.py`).
* Overloading `st.write()` with large objects → slow rendering.
* Not separating UI code from **data-processing logic** → messy scripts.

---

## **1.9 Interview Questions (Basics)**

1. **Q:** What is Streamlit?
   **A:** A Python framework to build interactive web apps for data science and ML, emphasizing simplicity and speed.

2. **Q:** How is Streamlit different from Flask/Django?
   **A:** Streamlit is **declarative** and data-focused; Flask/Django are general-purpose web frameworks requiring more boilerplate.

3. **Q:** How do you run a Streamlit app?
   **A:** `streamlit run app.py` in terminal.

4. **Q:** Name the main text display functions in Streamlit.
   **A:** `st.write()`, `st.text()`, `st.header()`, `st.subheader()`, `st.markdown()`, `st.code()`

5. **Q:** How do you add interactivity?
   **A:** Using widgets like `st.button`, `st.slider`, `st.selectbox`, etc.

6. **Q:** Difference between `st.table()` and `st.dataframe()`?
   **A:** `st.table()` → static, `st.dataframe()` → interactive (scrollable, sortable).

7. **Q:** How to display a Pandas DataFrame?
   **A:** `st.dataframe(df)` or `st.table(df)`

8. **Q:** How to add a sidebar?
   **A:** Using `st.sidebar` (e.g., `st.sidebar.selectbox(...)`)

9. **Q:** What is `st.write()` used for?
   **A:** Universal display function for text, data, charts, or objects.

10. **Q:** Mention common mistakes when starting with Streamlit.
    **A:** Running script via `python` instead of `streamlit run`, overloading `st.write()` with large objects, mixing UI and logic.

---

# **Module 2: Layouts & UI Components**

## **2.1 Introduction**

* Streamlit apps are **linear by default** – widgets and outputs appear top-to-bottom.
* **Layouts and UI components** help organize content, make apps visually appealing, and improve usability.
* Key areas:

  * Page layout (full-width, sidebar)
  * Columns
  * Tabs & expanders
  * Forms
  * Media (images, videos, audio)
  * Advanced UI tricks for production apps

---

## **2.2 Page Configuration**

* Set **page title, icon, layout, initial sidebar state**
* Use `st.set_page_config()` at the **very top of the script** (before any widgets)

```python
import streamlit as st

st.set_page_config(
    page_title="My Dashboard",
    page_icon="📊",
    layout="wide",  # options: "centered" (default), "wide"
    initial_sidebar_state="expanded"  # options: "collapsed", "auto"
)
```

* **Why important:** Helps in branding, app aesthetics, and wider layouts for dashboards.

---

## **2.3 Sidebar**

* **Sidebar** is used for **navigation, filters, settings**
* Example:

```python
st.sidebar.title("Filters")
option = st.sidebar.selectbox("Select category", ["A", "B", "C"])
st.sidebar.slider("Select range", 0, 100, (10, 50))
st.write(f"You selected: {option}")
```

* **Best Practices:**

  * Place **navigation and global controls** in the sidebar.
  * Avoid overcrowding: group controls logically.
* **Common mistakes:** Using sidebar widgets for content that should be in main area → confusing UX.

---

## **2.4 Columns**

* **Use-case:** Place multiple elements **side by side**.
* Example:

```python
col1, col2, col3 = st.columns(3)

col1.metric("Temperature", "22°C", "+2°C")
col2.metric("Humidity", "70%", "-5%")
col3.metric("Wind", "15 km/h", "+1 km/h")
```

* **Tips:**

  * Combine with charts, images, or KPIs.
  * Columns **share width equally** by default.
  * Flexible width: `st.columns([2,1,1])` → first column twice as wide.

---

## **2.5 Expanders**

* **Use-case:** Hide **optional details** to reduce clutter.
* Example:

```python
with st.expander("More details"):
    st.write("Here is some extra information...")
```

* **Best Practices:** Use for **logs, explanations, or advanced options**.

---

## **2.6 Tabs**

* **Use-case:** Organize content in **different views without scrolling**
* Example:

```python
tab1, tab2 = st.tabs(["Data", "Charts"])

with tab1:
    st.write("Data view")
with tab2:
    st.line_chart([1, 2, 3, 4])
```

* **Tips:** Great for separating **raw data vs visualizations** in dashboards.

---

## **2.7 Forms**

* **Why forms?**

  * Widgets usually **update in real-time**.
  * Forms allow **batch submission** → useful for input-heavy apps.

```python
with st.form("my_form"):
    name = st.text_input("Name")
    age = st.number_input("Age", 0, 120)
    submit = st.form_submit_button("Submit")

if submit:
    st.write(f"Hello {name}, age {age}")
```

* **Best Practices:**

  * Use for **search filters, registration, ML input forms**
  * Avoid real-time widgets inside forms; forms control submission explicitly.

---

## **2.8 Media Integration**

* **Images**

```python
st.image("logo.png", caption="Company Logo", use_column_width=True)
```

* **Video**

```python
st.video("intro.mp4")
```

* **Audio**

```python
st.audio("music.mp3")
```

* **Tips:**

  * Optimize media size for **fast app loading**.
  * Use `use_column_width=True` for responsive display.

---

## **2.9 Advanced Layout Tricks**

* **Container blocks**

```python
with st.container():
    st.write("Grouped content")
```

* **Empty placeholders (dynamic updates)**

```python
placeholder = st.empty()
placeholder.text("Loading...")
# Later update
placeholder.text("Done!")
```

* **Columns inside containers** → nested layouts for **complex dashboards**.

* **Best Practices:**

  * Avoid deeply nested columns → hard to maintain.
  * Combine sidebar + columns + expanders → clean, production-ready dashboards.

---

## **2.10 Common Mistakes**

* Overcrowding UI → confusing users.
* Using **too many nested columns** → layout breaks on smaller screens.
* Placing `st.set_page_config()` **after widgets** → raises error.
* Forgetting **forms** for batch inputs → unintentional live updates.

---

## **2.11 Interview Questions (Layouts & UI)**

1. **Q:** How do you set the layout of a Streamlit app?
   **A:** Using `st.set_page_config(layout="wide" or "centered")` at the top of the script.

2. **Q:** What is the purpose of the sidebar?
   **A:** For navigation, global controls, and filters; keeps main area uncluttered.

3. **Q:** Difference between `st.columns` and `st.container`?
   **A:** `st.columns` → horizontal split; `st.container` → groups widgets vertically as a block.

4. **Q:** How do you create tabs in Streamlit?
   **A:** Using `st.tabs(["Tab1","Tab2"])` and writing content inside `with tab:` blocks.

5. **Q:** Why use expanders?
   **A:** To hide optional details, reduce clutter, improve UX.

6. **Q:** How does a form differ from regular widgets?
   **A:** Form batches inputs; widgets outside forms update instantly.

7. **Q:** How do you add media in Streamlit?
   **A:** `st.image()`, `st.video()`, `st.audio()`.

8. **Q:** Explain placeholder usage.
   **A:** Use `st.empty()` to reserve space and update content dynamically.

9. **Q:** How to make columns of unequal width?
   **A:** `st.columns([2,1,1])` → first column is double width.

10. **Q:** Common mistakes with layout design?
    **A:** Overcrowding UI, deeply nested columns, misplacing `st.set_page_config()`, not using forms for batch inputs.

---

# **Module 3: Widgets & Interactivity**

## **3.1 Introduction**

* Streamlit is **reactive**: the app reruns top-to-bottom whenever a widget’s value changes.
* Widgets are the **main mechanism** for user input:

  * Buttons, sliders, text input, checkboxes, selection controls.
* Key goals in this module:

  * Master all widget types
  * Understand **callback and conditional logic**
  * Handle **real-time updates vs batch updates**
  * Avoid common pitfalls like **unnecessary reruns**

---

## **3.2 Widget Overview**

| Widget               | Use Case           | Example                                            |
| -------------------- | ------------------ | -------------------------------------------------- |
| `st.button()`        | Trigger actions    | `st.button("Click me")`                            |
| `st.checkbox()`      | Toggle options     | `st.checkbox("Show details")`                      |
| `st.radio()`         | Single choice      | `st.radio("Pick one", ["A","B"])`                  |
| `st.selectbox()`     | Dropdown           | `st.selectbox("Select", ["X","Y","Z"])`            |
| `st.multiselect()`   | Multiple selection | `st.multiselect("Select multiple", ["X","Y","Z"])` |
| `st.slider()`        | Numeric range      | `st.slider("Select", 0, 100, 50)`                  |
| `st.text_input()`    | Text input         | `st.text_input("Enter name")`                      |
| `st.number_input()`  | Numeric input      | `st.number_input("Age", 0, 100)`                   |
| `st.text_area()`     | Multiline text     | `st.text_area("Describe")`                         |
| `st.date_input()`    | Date picker        | `st.date_input("Select date")`                     |
| `st.time_input()`    | Time picker        | `st.time_input("Select time")`                     |
| `st.file_uploader()` | Upload files       | `st.file_uploader("Upload CSV")`                   |
| `st.color_picker()`  | Pick color         | `st.color_picker("Pick a color")`                  |

---

## **3.3 Handling Widget Values**

* **Widgets return values**, which should be stored in variables:

```python
import streamlit as st

name = st.text_input("Enter your name")
age = st.number_input("Age", 0, 120)

st.write(f"Hello {name}, you are {age} years old")
```

* **Key idea:** Whenever a widget changes, **Streamlit reruns the script** from top-to-bottom.
* **Best practices:**

  * Minimize heavy computations at the top; use caching (later module).
  * Use conditional logic to update outputs only when needed.

---

## **3.4 Buttons and Callbacks**

* **Button example:**

```python
if st.button("Click me"):
    st.write("Button clicked!")
```

* **Common pattern:** Perform **actions on click**, not continuously.
* **Tips:**

  * Avoid putting expensive computations directly at top-level; wrap in functions triggered by button.

---

## **3.5 Real-time vs Batch Updates**

* Widgets **update immediately** unless in a form.
* Use **forms** for batch input (covered in Module 2):

```python
with st.form("my_form"):
    name = st.text_input("Name")
    submit = st.form_submit_button("Submit")
    if submit:
        st.write(f"Hello {name}")
```

* **Best practices:**

  * Use forms for multiple interdependent inputs.
  * Avoid excessive reruns with expensive computations.

---

## **3.6 Conditional Rendering**

* Show/hide widgets or outputs based on conditions:

```python
show_details = st.checkbox("Show details")
if show_details:
    st.write("Here are the details...")
```

* **Tips:**

  * Helps create **clean, dynamic UIs**.
  * Avoid using nested loops for conditional rendering → slows app.

---

## **3.7 Advanced Selection Widgets**

* **Multiselect**

```python
choices = st.multiselect("Pick fruits", ["Apple", "Banana", "Cherry"])
st.write("You selected:", choices)
```

* **Slider for ranges**

```python
start, end = st.slider("Select range", 0, 100, (10, 50))
st.write(f"Range: {start}-{end}")
```

* **Date & time pickers**

```python
import datetime
d = st.date_input("Pick date", datetime.date.today())
t = st.time_input("Pick time", datetime.datetime.now().time())
st.write(d, t)
```

---

## **3.8 Interactivity Patterns**

* **Dynamic charts**

```python
import pandas as pd
import numpy as np
import streamlit as st

n = st.slider("Number of points", 10, 100)
df = pd.DataFrame(np.random.randn(n, 2), columns=["x","y"])
st.line_chart(df)
```

* **Filtering DataFrames**

```python
import pandas as pd

df = pd.DataFrame({
    "Name": ["Alice","Bob","Charlie"],
    "Age": [25,30,35]
})
age_filter = st.slider("Minimum age", 0, 100, 30)
st.dataframe(df[df["Age"] >= age_filter])
```

* **Tips:**

  * Combine widgets + data filtering for interactive dashboards.
  * Use **placeholders** (`st.empty()`) to update outputs dynamically.

---

## **3.9 Common Mistakes with Widgets**

* Forgetting to **store widget return values** → app unresponsive.
* Performing **heavy computations outside button/form** → reruns slow.
* Overusing **checkboxes/radios** for mutually exclusive options → prefer `radio` or `selectbox`.
* Not handling **empty inputs** → crashes on `None` values.

---

## **3.10 Best Practices**

* Keep **UI responsive**:

  * Minimize expensive code at top-level.
  * Use `st.cache_data` or `st.cache_resource` for repeated computations (Module 4).
* Group related widgets in **sidebar, columns, or forms**.
* Use **placeholder widgets** for dynamic updates:

```python
placeholder = st.empty()
for i in range(5):
    placeholder.write(f"Step {i+1}")
```

* Avoid **deeply nested if-statements** → use functions for cleaner code.

---

## **3.11 Interview Questions (Widgets & Interactivity)**

1. **Q:** How does Streamlit handle widget interactions?
   **A:** The app reruns top-to-bottom whenever a widget value changes (reactive programming).

2. **Q:** How do you trigger actions only on button click?
   **A:** Wrap logic inside `if st.button("Click"):` block.

3. **Q:** Difference between real-time updates and forms?
   **A:** Real-time updates rerun app on widget change; forms batch inputs until submission.

4. **Q:** How to conditionally show/hide content?
   **A:** Use widget values in `if` statements.

5. **Q:** Difference between `st.selectbox` and `st.multiselect`?
   **A:** `selectbox` → single selection, `multiselect` → multiple selections.

6. **Q:** How to handle dynamic charts based on widget input?
   **A:** Use widget values to filter data and update charts in real-time.

7. **Q:** How to avoid heavy reruns with expensive computation?
   **A:** Use `st.cache_data`/`st.cache_resource` or wrap computation in button/form triggers.

8. **Q:** How to update outputs dynamically without rerunning full app?
   **A:** Use `st.empty()` placeholders and update them as needed.

9. **Q:** What are common mistakes with widgets?
   **A:** Not storing return values, overusing widgets, running heavy code top-level, not handling empty inputs.

10. **Q:** How can you improve widget-based UI performance?
    **A:** Use caching, forms, placeholders, sidebar grouping, and avoid nested loops in rendering.

---

# **Module 4: Caching & Performance Optimization**

## **4.1 Introduction**

* Streamlit reruns the entire script on **every widget interaction**.
* **Problem:** Without optimization, heavy computations, large datasets, or API calls slow down the app.
* **Solution:** Use **caching, memoization, and best practices** to improve speed and responsiveness.

Key concepts:

* `st.cache_data` → for functions returning **data** (like Pandas DataFrames, API responses)
* `st.cache_resource` → for functions returning **resources** (like database connections, ML models)
* **Memoization**
* **Efficient data handling**
* **Avoiding unnecessary reruns**

---

## **4.2 st.cache_data**

* **Purpose:** Cache **pure functions** that return data to avoid recomputation.
* **Basic Usage:**

```python
import streamlit as st
import pandas as pd
import time

@st.cache_data
def load_data(file_path):
    time.sleep(3)  # Simulate heavy computation
    return pd.read_csv(file_path)

data = load_data("data.csv")
st.dataframe(data)
```

* **Key points:**

  * Cached function **re-runs only if input arguments change**.
  * Streamlit **automatically invalidates cache** if function code changes.
  * Use for **data processing, API calls, reading large CSVs**.

---

## **4.3 st.cache_resource**

* **Purpose:** Cache **resources that are expensive to initialize** but can be reused.
* Examples: ML models, database connections, API clients.

```python
from sklearn.ensemble import RandomForestClassifier

@st.cache_resource
def load_model():
    model = RandomForestClassifier()
    # load trained weights here
    return model

model = load_model()
```

* **Best Practices:**

  * Do **not use for data** → use `st.cache_data` instead.
  * Useful for **connections, models, or external APIs**.

---

## **4.4 Memoization and Function Efficiency**

* Avoid repeating expensive operations in multiple places:

  ```python
  def compute_heavy(x):
      # expensive computation
      return x**2

  result = compute_heavy(10)  # Run once, reuse
  ```
* **Combine with caching:** Decorate expensive functions with `st.cache_data` or `st.cache_resource`.

---

## **4.5 Performance Tips for Data Handling**

1. **Load only necessary data:**

   * Use **columns selection** or `nrows` parameter in `pd.read_csv`.

2. **Use efficient data structures:**

   * Convert to `categorical` types if columns have repeated categories.
   * Use `numpy` arrays for large numeric computations.

3. **Chunk processing:**

   * Process data in **batches** instead of entire dataset at once.

4. **Filter before visualization:**

   * Apply filters using widgets **before plotting** to reduce memory load.

---

## **4.6 Optimizing Widget Updates**

* **Place expensive computations inside functions triggered by buttons/forms**:

  ```python
  if st.button("Run Analysis"):
      result = expensive_function()
      st.write(result)
  ```

* **Avoid top-level expensive code** → reruns trigger latency.

* **Use placeholders for live updates:**

  ```python
  placeholder = st.empty()
  for i in range(10):
      placeholder.text(f"Step {i}")
  ```

---

## **4.7 Asynchronous Calls (Optional)**

* Streamlit supports **async functions** for API calls:

  ```python
  import asyncio

  @st.cache_data
  async def fetch_data():
      await asyncio.sleep(2)
      return {"data": 123}

  data = asyncio.run(fetch_data())
  st.write(data)
  ```

* **Use-case:** Multiple API calls without blocking UI.

---

## **4.8 Common Mistakes**

* Using `st.cache` instead of the new `st.cache_data` / `st.cache_resource` → deprecated.
* Caching **mutable objects** and then modifying them → unexpected behavior.
* Performing heavy computations outside functions → slows reruns.
* Ignoring **input arguments** → cache may return wrong results if inputs change.

---

## **4.9 Best Practices**

* Cache **data** with `st.cache_data`.
* Cache **resources** (models, DB connections) with `st.cache_resource`.
* Minimize **top-level heavy code**; wrap in functions triggered by widgets.
* Use **placeholder widgets** for dynamic content.
* Avoid **nested expensive loops** in the main script.
* Combine **caching with efficient data handling** (filter before plotting, use correct data types).

---

## **4.10 Interview Questions (Caching & Performance)**

1. **Q:** What is caching in Streamlit and why is it important?
   **A:** Caching stores function outputs to avoid recomputation, improving app speed and performance.

2. **Q:** Difference between `st.cache_data` and `st.cache_resource`?
   **A:** `st.cache_data` → data (Pandas, API responses); `st.cache_resource` → resources (models, DB connections).

3. **Q:** What happens when the input argument to a cached function changes?
   **A:** Streamlit invalidates the cache and recomputes the function.

4. **Q:** Can you cache mutable objects?
   **A:** Avoid caching mutable objects that are modified after caching; it can cause inconsistent results.

5. **Q:** How to optimize heavy computations triggered by widgets?
   **A:** Wrap them inside functions triggered by **buttons** or **forms**, not top-level code.

6. **Q:** What is a common mistake with caching?
   **A:** Using deprecated `st.cache`, caching mutable objects, or ignoring input changes.

7. **Q:** How can you speed up large DataFrame visualizations?
   **A:** Filter data before plotting, select only needed columns, convert types to efficient formats.

8. **Q:** How do placeholders help performance?
   **A:** They allow dynamic content updates without rerunning the entire app.

9. **Q:** When to use `st.cache_resource` instead of `st.cache_data`?
   **A:** For objects initialized once and reused, like ML models, database connections, or API clients.

10. **Q:** How does Streamlit determine when to invalidate cache?
    **A:** Cache is invalidated if function code changes or input arguments differ from previous run.

---

# **Module 5: State Management & Session Handling**

## **5.1 Introduction**

* Streamlit apps **rerun top-to-bottom** whenever a widget changes.
* **Problem:** Without state management, user inputs, selections, or progress can be **lost on each rerun**.
* **Goal:** Learn how to **persist values**, manage multi-step interactions, and maintain per-user session data.

Key concepts:

* `st.session_state`
* Preserving widget values
* Managing multi-page or multi-step flows
* Resetting and updating state dynamically

---

## **5.2 Introduction to st.session_state**

* **Purpose:** Store variables that persist **across reruns**.
* **Basic usage:**

```python
import streamlit as st

# Initialize state variable
if "count" not in st.session_state:
    st.session_state.count = 0

# Button to increment
if st.button("Increment"):
    st.session_state.count += 1

st.write("Count:", st.session_state.count)
```

* **Key points:**

  * Works like a **dictionary**: `st.session_state["key"] = value`
  * Supports **widgets** (can store their values for persistence)
  * Essential for **multi-step forms and dashboards**

---

## **5.3 Linking Widgets to Session State**

* Widgets can be **linked to session state** using the `key` parameter:

```python
name = st.text_input("Enter name", key="name_input")
st.write("Hello", st.session_state.name_input)
```

* Benefits:

  * Preserves input after reruns
  * Allows programmatic **updating/resetting** of widget values

---

## **5.4 Updating Session State Dynamically**

* Programmatically update values:

```python
st.session_state.name_input = "Alice"
```

* Reset state on certain actions:

```python
if st.button("Reset"):
    st.session_state.name_input = ""
```

* **Tip:** Keep state updates outside heavy loops to prevent slow reruns.

---

## **5.5 Conditional Navigation & Multi-step Flows**

* Use `st.session_state` for **wizard-style forms or multi-step flows**:

```python
if "step" not in st.session_state:
    st.session_state.step = 1

if st.session_state.step == 1:
    st.write("Step 1")
    if st.button("Next"):
        st.session_state.step += 1
elif st.session_state.step == 2:
    st.write("Step 2")
```

* **Best Practices:**

  * Always initialize session keys at start
  * Avoid nested if-statements by using **functions per step**

---

## **5.6 Using Callbacks with Widgets**

* Widgets support **callback functions** that run when value changes:

```python
def on_change():
    st.session_state.message = "Button clicked!"

st.button("Click me", on_click=on_change)
st.write(st.session_state.get("message", ""))
```

* Useful for:

  * Updating session state without rerunning full script
  * Triggering dependent updates in dashboards

---

## **5.7 Multi-User Considerations**

* `st.session_state` is **per-user/session**, so it naturally supports multiple users without conflicts.
* Each browser session maintains its own session state.
* **Tip:** Avoid global variables for user-specific data in multi-user apps.

---

## **5.8 Common Mistakes**

* Forgetting to assign **unique keys** to widgets → state conflicts.
* Modifying state variables directly without considering rerun behavior.
* Overcomplicating session state with deeply nested structures.
* Using global variables for user-specific data → breaks multi-user support.

---

## **5.9 Best Practices**

* Always initialize session variables at script start:

```python
for key in ["count", "step", "name"]:
    if key not in st.session_state:
        st.session_state[key] = default_value
```

* Use **callbacks** for actions triggered by buttons or selections.
* Assign **unique keys** for widgets to prevent collisions.
* Reset state thoughtfully to avoid losing user inputs unintentionally.
* Use **session state + caching** together for optimized apps.

---

## **5.10 Interview Questions (State Management)**

1. **Q:** Why do we need `st.session_state` in Streamlit?
   **A:** To preserve user input, variables, and multi-step workflow data across reruns.

2. **Q:** How do you link a widget to session state?
   **A:** By assigning a `key` parameter to the widget, e.g., `st.text_input("Name", key="name")`.

3. **Q:** How can you update session state programmatically?
   **A:** `st.session_state.key = new_value`

4. **Q:** How to implement a multi-step form in Streamlit?
   **A:** Use a session variable (e.g., `step`) to track progress and conditionally render steps.

5. **Q:** Are session states shared across users?
   **A:** No, `st.session_state` is **per user/session**, supporting multi-user apps.

6. **Q:** What is a callback in Streamlit widgets?
   **A:** A function triggered automatically when a widget value changes (`on_change` or `on_click`).

7. **Q:** What happens if two widgets have the same key?
   **A:** Session state collisions occur → unexpected behavior.

8. **Q:** How can you reset session state?
   **A:** Assign new values to session keys programmatically, e.g., `st.session_state.key = default`.

9. **Q:** Can session state store complex objects?
   **A:** Yes, it can store dictionaries, lists, and custom objects, but ensure they are serializable if caching is used.

10. **Q:** How to combine session state with caching for performance?
    **A:** Use session state to store user-specific inputs and cached functions for heavy computations based on those inputs.

---

# **Module 6: Data Handling & Processing**

## **6.1 Introduction**

* Streamlit is widely used for **data apps**: dashboards, ML visualization, reporting.
* Efficient **data handling** improves app performance and usability.
* Key concepts:

  * Loading data from files, APIs, or databases
  * Data transformations & filtering
  * Displaying data efficiently (`st.dataframe`, `st.table`, charts)
  * Handling large datasets with caching and memory optimization

---

## **6.2 Loading Data**

### **6.2.1 From CSV / Excel**

```python
import streamlit as st
import pandas as pd

@st.cache_data
def load_csv(file_path):
    return pd.read_csv(file_path)

data = load_csv("data.csv")
st.dataframe(data)
```

* **Tips:**

  * Use `usecols` to select needed columns.
  * Use `nrows` for large files if sampling is acceptable.
  * Convert columns to **categorical** or optimized types for memory efficiency.

### **6.2.2 From APIs**

```python
import requests

@st.cache_data
def fetch_api_data(url):
    response = requests.get(url)
    return response.json()

data = fetch_api_data("https://api.example.com/data")
st.write(data)
```

* Cache API responses to avoid repeated calls.
* Handle errors with `try/except` and display user-friendly messages.

### **6.2.3 From Databases**

```python
import sqlite3

@st.cache_resource
def get_connection():
    conn = sqlite3.connect("my_db.db")
    return conn

conn = get_connection()
df = pd.read_sql("SELECT * FROM users", conn)
st.dataframe(df)
```

* Use **st.cache_resource** for persistent DB connections.
* Avoid creating a new connection on every rerun.

---

## **6.3 Data Transformation & Filtering**

* Use **Pandas** for transformations:

```python
# Filtering
filtered = data[data['age'] > 30]

# Aggregation
summary = data.groupby('department')['salary'].mean()

# Sorting
sorted_data = data.sort_values('salary', ascending=False)
```

* Combine with widgets for **dynamic filtering**:

```python
age_filter = st.slider("Minimum age", 18, 65, 30)
st.dataframe(data[data['age'] >= age_filter])
```

---

## **6.4 Handling Large Datasets**

* **Strategies:**

  1. **Lazy loading** / reading in chunks:

     ```python
     chunks = pd.read_csv("large.csv", chunksize=10000)
     for chunk in chunks:
         process(chunk)
     ```
  2. **Use caching** for processed results (`st.cache_data`)
  3. **Select only necessary columns**
  4. **Downsample for visualization**
* Streamlit renders only **visible rows** in `st.dataframe` → good for medium-size datasets.

---

## **6.5 Data Display**

* **st.dataframe:** Interactive, scrollable table
* **st.table:** Static table
* **st.json:** Display JSON data nicely
* **st.metric:** For KPIs
* **st.write:** Auto-detect type and render

```python
st.metric(label="Revenue", value="$1.2M", delta="+12%")
st.json({"name": "Alice", "age": 30})
```

* **Tips:**

  * Use `st.dataframe` for large datasets.
  * Use `st.table` for small, static tables.
  * Use **conditional formatting** in Pandas before displaying.

---

## **6.6 Integration with Visualization Libraries**

* Streamlit integrates with **Matplotlib, Seaborn, Plotly, Altair**:

```python
import altair as alt

chart = alt.Chart(data).mark_bar().encode(
    x='department',
    y='salary'
)
st.altair_chart(chart, use_container_width=True)
```

* Best practices:

  * Filter data before plotting.
  * Use `use_container_width=True` for responsive charts.
  * Cache computations for large datasets.

---

## **6.7 File Upload & Download (Preview)**

* Upload files:

```python
uploaded_file = st.file_uploader("Upload CSV", type=["csv"])
if uploaded_file:
    df = pd.read_csv(uploaded_file)
    st.dataframe(df)
```

* Download files:

```python
st.download_button("Download CSV", df.to_csv(index=False), "data.csv")
```

* Useful for **user-driven data processing apps**.

---

## **6.8 Common Mistakes**

* Loading entire large datasets on every rerun → slow app.
* Not caching API calls or database queries → repeated network calls.
* Using `st.write(data)` for very large DataFrames → slow rendering.
* Forgetting to filter before visualization → memory overload.
* Modifying original DataFrame instead of creating filtered copies → bugs in multi-user apps.

---

## **6.9 Best Practices**

* Use `st.cache_data` for expensive data loading/processing.
* Filter and transform **before rendering**.
* Prefer **vectorized operations** over loops (Pandas / NumPy).
* Downsample or paginate large tables when displaying.
* Always handle exceptions for file uploads, API calls, or DB queries.

---

## **6.10 Interview Questions (Data Handling)**

1. **Q:** How do you load large CSV files efficiently in Streamlit?
   **A:** Use `pd.read_csv` with `usecols`, `nrows`, or chunks; cache results with `st.cache_data`.

2. **Q:** Difference between `st.dataframe` and `st.table`?
   **A:** `st.dataframe` is interactive and scrollable; `st.table` is static.

3. **Q:** How do you persist API responses?
   **A:** Use `st.cache_data` to store API responses and avoid repeated network calls.

4. **Q:** How do you filter DataFrame based on widget input?
   **A:** Use session state or widget value in Pandas filtering: `data[data['age'] >= st.slider(...)]`.

5. **Q:** How to display JSON data neatly?
   **A:** Use `st.json(data)`.

6. **Q:** How do you handle multi-user apps with shared datasets?
   **A:** Avoid global variables; use session state per user and cached functions for read-only datasets.

7. **Q:** Best practices for visualizing large datasets?
   **A:** Filter, aggregate, or downsample before plotting; cache computations.

8. **Q:** How do you handle exceptions when loading files or API calls?
   **A:** Use `try/except` and display user-friendly error messages.

9. **Q:** How to integrate with Plotly/Altair?
   **A:** Use `st.plotly_chart` or `st.altair_chart` with `use_container_width=True` for responsive plots.

10. **Q:** Why cache data processing functions in Streamlit?
    **A:** To avoid recomputation, improve app speed, and reduce server load.

---

# **Module 7: File Uploads & Downloads**

## **7.1 Introduction**

* Streamlit allows **easy upload and download of files**.
* Common use cases:

  * Users uploading CSV, Excel, or images for analysis
  * Providing processed results for download
  * Supporting multi-format outputs (CSV, Excel, PDF, JSON)
* Key widgets:

  * `st.file_uploader`
  * `st.download_button`

---

## **7.2 File Uploads with `st.file_uploader`**

### **7.2.1 Basic Usage**

```python
import streamlit as st
import pandas as pd

uploaded_file = st.file_uploader("Upload a CSV file", type=["csv"])

if uploaded_file:
    df = pd.read_csv(uploaded_file)
    st.dataframe(df)
```

* **Parameters:**

  * `label` – Widget label
  * `type` – Allowed file types (e.g., `["csv", "xlsx"]`)
  * `accept_multiple_files` – `True` for multiple file uploads
  * `key` – Unique identifier to store state

---

### **7.2.2 Uploading Multiple Files**

```python
uploaded_files = st.file_uploader("Upload files", type=["csv"], accept_multiple_files=True)

for file in uploaded_files:
    df = pd.read_csv(file)
    st.write(f"File: {file.name}")
    st.dataframe(df)
```

* Useful for batch processing datasets.

---

### **7.2.3 Uploading Images / Media**

```python
from PIL import Image

image_file = st.file_uploader("Upload an image", type=["png", "jpg", "jpeg"])
if image_file:
    img = Image.open(image_file)
    st.image(img, caption="Uploaded Image", use_column_width=True)
```

* Can be extended to ML apps for image prediction.

---

## **7.3 File Downloads with `st.download_button`**

### **7.3.1 Basic CSV Download**

```python
csv = df.to_csv(index=False)
st.download_button(
    label="Download CSV",
    data=csv,
    file_name="processed_data.csv",
    mime="text/csv"
)
```

* **Parameters:**

  * `label` – Button label
  * `data` – File content (string, bytes, or buffer)
  * `file_name` – Suggested file name for download
  * `mime` – MIME type (`text/csv`, `application/json`, etc.)
  * `key` – Optional unique key

---

### **7.3.2 Downloading Excel Files**

```python
excel_file = df.to_excel("data.xlsx", index=False)
st.download_button(
    label="Download Excel",
    data=excel_file,
    file_name="data.xlsx",
    mime="application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"
)
```

* Convert DataFrame to bytes or use `BytesIO` for memory-efficient downloads:

```python
from io import BytesIO

output = BytesIO()
df.to_excel(output, index=False)
st.download_button("Download Excel", data=output.getvalue(), file_name="data.xlsx")
```

---

### **7.3.3 Downloading JSON**

```python
import json

json_data = df.to_json(orient="records")
st.download_button(
    label="Download JSON",
    data=json_data,
    file_name="data.json",
    mime="application/json"
)
```

---

## **7.4 Real-World Use Cases**

1. **ML Apps:** Upload dataset → train model → download predictions
2. **Dashboards:** Export filtered tables or charts
3. **Image Processing:** Upload images → apply transformations → download results

---

## **7.5 Common Mistakes**

* Not using `BytesIO` for non-text formats → broken downloads
* Allowing **large uploads** without validation → memory issues
* Forgetting to specify `mime` type → browser may not recognize file
* Using global variables for file data → breaks multi-user apps

---

## **7.6 Best Practices**

* **Validate uploaded files:** size, type, content
* **Use session state** for storing uploaded files temporarily
* **Cache heavy processing** on uploaded files to improve performance
* **Provide meaningful filenames** for downloads
* **Stream files instead of reading all into memory** for large files

---

## **7.7 Interview Questions (File Uploads & Downloads)**

1. **Q:** How do you allow users to upload files in Streamlit?
   **A:** Use `st.file_uploader()` with optional type restrictions.

2. **Q:** How do you enable uploading multiple files at once?
   **A:** Set `accept_multiple_files=True` in `st.file_uploader`.

3. **Q:** How do you display uploaded images?
   **A:** Use PIL to open the file and `st.image()` to render.

4. **Q:** How do you allow users to download processed data?
   **A:** Use `st.download_button()` with the file content and MIME type.

5. **Q:** How can you download Excel or JSON files?
   **A:** Convert DataFrame to bytes (Excel via `BytesIO`, JSON via `to_json`) and pass to `st.download_button`.

6. **Q:** Why should you validate uploaded files?
   **A:** To prevent memory issues, security risks, and incorrect processing.

7. **Q:** How do you handle large uploads efficiently?
   **A:** Limit file size, read in chunks, and cache heavy computations.

8. **Q:** Can multiple users upload files simultaneously without conflicts?
   **A:** Yes, if you store uploaded data in `st.session_state` or handle per-user session data.

9. **Q:** What is the `mime` parameter in `st.download_button` for?
   **A:** Specifies the file type so the browser can handle the download correctly.

10. **Q:** How do you temporarily store uploaded files for processing?
    **A:** Use `BytesIO` or store in `st.session_state` during the session.

---

# **Module 8: APIs, Databases, and Integrations**

## **8.1 Introduction**

* Most production apps **don’t rely on local data only**.
* Streamlit provides tools to **fetch data from APIs, query databases, and integrate with third-party services**.
* Key concepts:

  * REST APIs (GET, POST requests)
  * Database connections (SQL, NoSQL)
  * Authentication & secure credentials
  * Performance optimization with caching

---

## **8.2 Working with APIs**

### **8.2.1 Fetching Data from APIs**

```python
import streamlit as st
import requests

@st.cache_data
def fetch_data(url):
    response = requests.get(url)
    if response.status_code == 200:
        return response.json()
    else:
        st.error(f"Error: {response.status_code}")
        return None

url = "https://api.example.com/data"
data = fetch_data(url)
st.write(data)
```

* **Best Practices:**

  * Cache API responses with `st.cache_data` to avoid repeated calls.
  * Handle errors (`try/except`) and non-200 status codes.
  * Respect API rate limits.

---

### **8.2.2 Sending Data to APIs**

```python
payload = {"name": "Alice", "age": 30}
response = requests.post("https://api.example.com/create", json=payload)
if response.status_code == 201:
    st.success("Data saved successfully!")
```

* Useful for submitting forms or ML predictions to backend servers.

---

## **8.3 Working with Databases**

### **8.3.1 SQL Databases (SQLite / PostgreSQL / MySQL)**

```python
import sqlite3
import pandas as pd

@st.cache_resource
def get_connection():
    conn = sqlite3.connect("my_db.db")
    return conn

conn = get_connection()
df = pd.read_sql("SELECT * FROM users", conn)
st.dataframe(df)
```

* **Key points:**

  * Use `st.cache_resource` for persistent DB connections.
  * Avoid opening a new connection on every rerun.
  * Use parameterized queries to prevent SQL injection.

---

### **8.3.2 NoSQL Databases (MongoDB Example)**

```python
from pymongo import MongoClient

@st.cache_resource
def get_mongo_client(uri):
    return MongoClient(uri)

client = get_mongo_client("mongodb://localhost:27017/")
db = client["mydb"]
collection = db["users"]
data = list(collection.find())
st.write(data)
```

* NoSQL databases are suitable for **flexible schemas** or **unstructured data**.

---

## **8.4 Integrating Authentication and Secrets**

* Store **API keys, database passwords, or other secrets** securely:

  * `st.secrets` for Streamlit Cloud deployment
  * `.streamlit/secrets.toml` locally

```toml
[api]
key = "your_api_key_here"
```

```python
import streamlit as st
api_key = st.secrets["api"]["key"]
```

* **Never hard-code credentials** in the script.

---

## **8.5 Real-World Integration Examples**

1. **Weather Dashboard:** Fetch live weather data from API
2. **Stock Prices App:** Query financial API and display charts
3. **ML Prediction Tool:** Upload data → send to API → show prediction
4. **CRM Dashboard:** Connect to PostgreSQL/MongoDB and filter records

---

## **8.6 Performance Considerations**

* **Cache expensive operations** (API calls, DB queries) using:

  * `@st.cache_data` → caching return data
  * `@st.cache_resource` → caching persistent resources like DB connections
* Avoid **re-querying DBs or APIs on every widget change**
* Use **pagination** or **query limits** for large datasets

---

## **8.7 Common Mistakes**

* Not caching API calls or DB connections → slow app
* Hard-coding credentials → security risk
* Fetching entire datasets instead of filtered queries
* Ignoring rate limits or query performance on external APIs
* Not handling errors → app crashes on bad responses

---

## **8.8 Best Practices**

* Use `st.cache_resource` for persistent connections.
* Use `st.cache_data` for expensive data fetching/processing.
* Always **validate and sanitize inputs** before sending to API or DB.
* Store secrets securely using `st.secrets`.
* Implement **try/except** for network errors, timeouts, or DB failures.
* For multi-user apps, ensure queries are **user-specific** and avoid global state conflicts.

---

## **8.9 Interview Questions (APIs & Databases)**

1. **Q:** How do you fetch data from an API in Streamlit?
   **A:** Use `requests.get()` or `requests.post()` and cache responses with `st.cache_data`.

2. **Q:** How do you connect Streamlit to a database?
   **A:** Use Python DB connectors (e.g., `sqlite3`, `psycopg2`, `pymongo`) and cache the connection with `st.cache_resource`.

3. **Q:** Why use `st.cache_data` vs `st.cache_resource`?
   **A:** `st.cache_data` caches return values of functions (e.g., API data), `st.cache_resource` caches persistent objects like DB connections.

4. **Q:** How do you securely store API keys in Streamlit?
   **A:** Use `st.secrets` or `.streamlit/secrets.toml`; never hard-code keys.

5. **Q:** How to handle errors when fetching API data?
   **A:** Use `try/except` and check `response.status_code`.

6. **Q:** How do you send data to an API?
   **A:** Use `requests.post()` with JSON payloads.

7. **Q:** How to query large datasets efficiently from a database?
   **A:** Use filtered queries, limits, and pagination instead of fetching the entire table.

8. **Q:** How do you ensure multi-user safety with database connections?
   **A:** Use session-local variables or connection pools; avoid global mutable state.

9. **Q:** How do you integrate MongoDB with Streamlit?
   **A:** Use `pymongo.MongoClient`, cache the client with `st.cache_resource`, and query collections as needed.

10. **Q:** Why is caching important for API or DB integrations?
    **A:** To reduce latency, avoid redundant network calls, and improve app performance.

---

# **Module 9: Multi-Page Apps & Navigation**

## **9.1 Introduction**

* **Single-page Streamlit apps** can become cluttered with many widgets and outputs.
* Multi-page apps improve:

  * **Organization**: separate concerns by pages
  * **UX**: cleaner navigation for users
  * **Maintainability**: easier to extend and debug
* Streamlit supports multi-page apps **natively** (v1.10+) or via **custom navigation logic**.

---

## **9.2 Native Multi-Page Apps (Streamlit 1.10+)**

### **9.2.1 Structure**

```
my_app/
├─ Home.py
├─ Data_Analysis.py
├─ Predictions.py
├─ requirements.txt
└─ .streamlit/
```

* Each `.py` file becomes a **page** automatically.
* The app sidebar automatically displays **page names**.

```python
# Home.py
import streamlit as st
st.title("Home Page")
st.write("Welcome to the multi-page Streamlit app!")
```

* Users can switch pages via the sidebar menu generated by Streamlit.

---

### **9.2.2 Page Configuration (Optional)**

```python
# Data_Analysis.py
import streamlit as st

st.set_page_config(
    page_title="Data Analysis",
    page_icon="📊",
    layout="wide"
)

st.title("Data Analysis Page")
```

* **Parameters:**

  * `page_title`: title in browser tab
  * `page_icon`: icon emoji
  * `layout`: `"wide"` or `"centered"`
  * `initial_sidebar_state`: `"expanded"`, `"collapsed"`, `"auto"`

---

## **9.3 Custom Navigation (Single File)**

Sometimes you may want to **simulate multi-page navigation in a single file**.

```python
import streamlit as st

st.sidebar.title("Navigation")
page = st.sidebar.radio("Go to", ["Home", "Data Analysis", "Predictions"])

if page == "Home":
    st.title("Home Page")
elif page == "Data Analysis":
    st.title("Data Analysis Page")
else:
    st.title("Predictions Page")
```

* Useful when:

  * Small apps with few pages
  * You want dynamic navigation without multiple files

---

## **9.4 Tabs & Containers (Optional Sub-Pages)**

* For grouping related content inside a page:

```python
tab1, tab2 = st.tabs(["Summary", "Charts"])
with tab1:
    st.write("Summary statistics here")
with tab2:
    st.line_chart([1, 5, 2, 6])
```

* **`st.container()`** can also be used to structure sections.

---

## **9.5 Real-World Use Cases**

1. **Data Dashboards** – separate tabs/pages for KPIs, charts, and predictions
2. **ML Apps** – pages for data upload, model training, predictions
3. **Admin Panels** – pages for user management, logs, and reports

---

## **9.6 Common Mistakes**

* Using **global variables across pages** → can break multi-user apps
* Not caching data → duplicate computations on each page
* Overloading a single page → makes native multi-page features useless
* Hard-coding navigation instead of using **sidebar radio or native pages**

---

## **9.7 Best Practices**

* Use **native multi-page structure** for production apps
* Keep **page-specific code modular**
* Cache **shared data** across pages using `st.cache_data`
* Avoid **session state conflicts** between pages
* Use **tabs and containers** for logical grouping inside a page

---

## **9.8 Interview Questions (Multi-Page & Navigation)**

1. **Q:** How do you create a multi-page Streamlit app?
   **A:** By placing multiple `.py` files in the app folder; each file becomes a page automatically.

2. **Q:** How can you customize page titles and icons?
   **A:** Use `st.set_page_config(page_title="Title", page_icon="📊")` at the top of each page.

3. **Q:** How do you create a multi-page app in a single file?
   **A:** Use `st.sidebar.radio()` or `st.selectbox()` to switch between pages.

4. **Q:** How do tabs differ from multi-page navigation?
   **A:** Tabs are **subsections within a page**, while pages are separate views in the app sidebar.

5. **Q:** Why is modular code important in multi-page apps?
   **A:** Improves maintainability, readability, and avoids conflicts between pages.

6. **Q:** Can session state persist across pages?
   **A:** Yes, `st.session_state` can store variables accessible across pages.

7. **Q:** How can you avoid recomputation when switching pages?
   **A:** Cache expensive data using `st.cache_data` or `st.cache_resource`.

8. **Q:** What is the difference between `st.container` and `st.tabs`?
   **A:** `st.container` is a general layout block, `st.tabs` provides interactive tabbed navigation inside a page.

9. **Q:** How do you handle multi-user navigation conflicts?
   **A:** Use `st.session_state` to store user-specific page state, avoiding global variables.

10. **Q:** Can Streamlit automatically generate a sidebar menu for pages?
    **A:** Yes, placing multiple `.py` files in the app folder creates an automatic sidebar menu.

---

# **Module 10: Advanced Concepts & Production Readiness**

## **10.1 Introduction**

* Beyond basic widgets and pages, production apps require:

  * **Efficient performance** (caching, lazy loading)
  * **State management** across user sessions
  * **Secure handling** of secrets and environment variables
  * **Logging, error handling, and monitoring**
  * **Modular, maintainable architecture**
  * **Integration with APIs, databases, and external services**
  * **Deployment readiness** (Streamlit Cloud, Docker, AWS, etc.)

---

## **10.2 Caching & Performance Optimization**

### **10.2.1 `st.cache_data`**

* Caches **return values** of functions that process data.
* Reduces repeated computation on reruns.

```python
import streamlit as st
import pandas as pd

@st.cache_data
def load_data(file_path):
    df = pd.read_csv(file_path)
    return df

df = load_data("data.csv")
st.dataframe(df)
```

* **Use Cases:** API responses, heavy computations, data preprocessing

---

### **10.2.2 `st.cache_resource`**

* Caches **persistent objects** like DB connections, ML models, or API clients.

```python
@st.cache_resource
def get_db_connection():
    import sqlite3
    conn = sqlite3.connect("my_db.db")
    return conn
```

* Avoids creating new connections on every rerun.

---

### **10.2.3 Best Practices for Caching**

* **Invalidate cache** when input parameters change.
* Use `ttl` parameter for **time-limited caching**.
* Avoid caching **mutable objects** that change outside function scope.
* Combine caching with **session_state** for per-user data.

---

## **10.3 State Management & Session Handling**

* Streamlit **reruns the script** on each interaction → state can be lost.
* Use `st.session_state` to **persist variables**.

```python
if "counter" not in st.session_state:
    st.session_state.counter = 0

if st.button("Increment"):
    st.session_state.counter += 1

st.write("Counter:", st.session_state.counter)
```

* **Use Cases:**

  * Multi-page apps
  * User-specific input persistence
  * Caching temporary results for a session

---

## **10.4 Secrets & Environment Variables**

* Use `st.secrets` to store sensitive data (API keys, passwords):

**`.streamlit/secrets.toml`**

```toml
[api]
key = "YOUR_API_KEY"
```

**Access in code:**

```python
import streamlit as st
api_key = st.secrets["api"]["key"]
```

* **Alternative:** Use environment variables for local development.

---

## **10.5 Logging, Error Handling & Monitoring**

* Logging important for debugging and production monitoring:

```python
import logging

logging.basicConfig(level=logging.INFO)
logging.info("App started")
```

* Catch exceptions gracefully:

```python
try:
    result = 10 / 0
except ZeroDivisionError as e:
    st.error(f"Error: {e}")
```

* **Monitoring:** Use external services (e.g., Sentry) for real-time error tracking.

---

## **10.6 App Structure & File Organization**

**Recommended structure:**

```
my_app/
├─ pages/
│   ├─ home.py
│   ├─ analysis.py
│   └─ predictions.py
├─ utils/
│   ├─ data_loader.py
│   └─ helpers.py
├─ assets/         # images, icons
├─ requirements.txt
├─ .streamlit/
│   └─ secrets.toml
└─ main.py
```

* **Benefits:**

  * Modular code
  * Easy maintenance and testing
  * Clear separation of logic, UI, and assets

---

## **10.7 Connecting APIs & Databases in Production**

* Always **cache connections** (`st.cache_resource`) and **query efficiently**.
* **Sanitize inputs** to prevent injection attacks.
* **Use async requests** or background processing for heavy API calls.
* Avoid long-running blocking operations in the main thread.

---

## **10.8 Authentication & Authorization (Overview)**

* Streamlit does not provide built-in authentication.
* Options:

  * Third-party auth packages (e.g., `streamlit-authenticator`)
  * OAuth2 / Single Sign-On (SSO)
  * Custom login pages storing credentials securely
* Always store **hashed passwords** if implementing custom auth.

---

## **10.9 Deployment Considerations**

* **Streamlit Cloud**

  * Easiest deployment
  * Supports secrets management, GitHub integration
* **Docker**

  * Containerize apps for scalable deployment
  * Ensures dependency isolation
* **AWS / GCP / Azure**

  * Use EC2, ECS, or App Runner
  * Integrate with logging and monitoring tools

---

## **10.10 Common Mistakes in Production Apps**

* Forgetting caching → slow apps
* Hard-coding secrets → security risks
* Using global variables for session data → multi-user issues
* Overloading a single page → poor UX
* Not handling API/database errors → app crashes
* Ignoring deployment-specific configs (ports, environment variables)

---

## **10.11 Best Practices for Production**

1. **Modular app structure** → easy testing & maintenance
2. **Cache expensive operations** → improve performance
3. **Session state** → persist per-user data
4. **Use secrets management** → never hard-code credentials
5. **Error handling & logging** → ensure robust monitoring
6. **Efficient API/DB integration** → minimize latency
7. **Responsive UI & layout** → improve user experience
8. **Deployment-ready code** → containerize for production

---

## **10.12 Interview Questions (Advanced / Production Concepts)**

1. **Q:** Difference between `st.cache_data` and `st.cache_resource`?
   **A:** `st.cache_data` caches function return values; `st.cache_resource` caches persistent objects like DB connections or models.

2. **Q:** How do you persist variables across Streamlit reruns?
   **A:** Use `st.session_state` to store per-user variables.

3. **Q:** How do you securely manage API keys in Streamlit?
   **A:** Store them in `st.secrets` or environment variables.

4. **Q:** How do you handle errors gracefully in Streamlit?
   **A:** Use `try/except` blocks and display messages with `st.error()`.

5. **Q:** How do you structure a production-ready Streamlit app?
   **A:** Use modular directories (`pages`, `utils`, `assets`), keep main logic separate, and manage secrets.

6. **Q:** How to optimize performance for large datasets?
   **A:** Use caching, query filtering, and lazy loading.

7. **Q:** How to integrate authentication in Streamlit?
   **A:** Use third-party packages, OAuth2, or custom login pages with hashed passwords.

8. **Q:** Why is caching important for API and database operations?
   **A:** Reduces latency, prevents repeated computation, and improves user experience.

9. **Q:** How do you deploy Streamlit apps on Docker?
   **A:** Create a Dockerfile with dependencies, expose port 8501, and run container.

10. **Q:** How do you monitor and log a production Streamlit app?
    **A:** Use Python `logging`, or integrate with monitoring services like Sentry or CloudWatch.

---

# **Module 11: Deployment of Streamlit Apps**

## **11.1 Introduction**

* Deployment is the **final step** after building a Streamlit app.

* Considerations before deployment:

  * Environment setup (`requirements.txt`, Python version)
  * Secret management
  * Performance (caching, lightweight operations)
  * Security (authentication, API keys)
  * Port configuration (Streamlit default: `8501`)

* Common deployment platforms:

  * **Streamlit Cloud** (simplest)
  * **Docker** (containerization)
  * **AWS / GCP / Azure** (cloud infrastructure)
  * **Heroku** (alternative PaaS)
  * **Local server / VPS**

---

## **11.2 Deployment on Streamlit Cloud**

### **11.2.1 Steps**

1. Push your app to **GitHub**.
2. Go to **[https://share.streamlit.io/](https://share.streamlit.io/)** and log in.
3. Click **New app → Select repository → Branch → Main file**.
4. Streamlit Cloud automatically:

   * Creates virtual environment
   * Installs packages from `requirements.txt`
   * Runs the app

### **11.2.2 Tips**

* Include `.streamlit/secrets.toml` for sensitive info.
* Use `st.set_page_config` for proper UI layout.
* Streamlit Cloud handles scaling automatically for small apps.

---

## **11.3 Deployment with Docker**

### **11.3.1 Dockerfile Example**

```dockerfile
# Use Python base image
FROM python:3.11-slim

# Set working directory
WORKDIR /app

# Copy app files
COPY . /app

# Install dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Expose Streamlit port
EXPOSE 8501

# Run Streamlit app
CMD ["streamlit", "run", "main.py", "--server.port=8501", "--server.address=0.0.0.0"]
```

### **11.3.2 Build & Run Container**

```bash
docker build -t my_streamlit_app .
docker run -p 8501:8501 my_streamlit_app
```

* **Benefits:**

  * Environment isolation
  * Portability
  * Easy scaling with Kubernetes or Docker Compose

---

## **11.4 Deployment on AWS**

### **11.4.1 Using EC2 Instance**

1. Launch **EC2 instance** (Ubuntu recommended)
2. SSH into the instance
3. Install Python & dependencies
4. Upload app code
5. Run Streamlit on port 8501
6. Open port 8501 in **security group**
7. Access via `http://<EC2_PUBLIC_IP>:8501`

### **11.4.2 Using AWS ECS / Fargate**

* Use Docker container image
* Deploy as scalable service
* Integrate **CloudWatch** for logs

---

## **11.5 Deployment on Other Platforms**

### **11.5.1 Heroku**

* Steps:

  1. Install Heroku CLI
  2. Create `Procfile`:

     ```
     web: streamlit run main.py --server.port=$PORT --server.address=0.0.0.0
     ```
  3. Push code to Heroku git repo
  4. Set `requirements.txt` and deploy

### **11.5.2 GCP / Azure**

* Can use **Compute Engine, App Engine, or container services**
* Deploy similar to Docker approach

---

## **11.6 Environment Variables & Secrets in Deployment**

* **Never hard-code credentials**
* Use platform-specific secret management:

  * **Streamlit Cloud:** `.streamlit/secrets.toml`
  * **Docker / VPS:** environment variables
  * **AWS:** Secrets Manager / Parameter Store
  * **Heroku:** Config Vars

---

## **11.7 Monitoring & Logging**

* Essential for production apps:

  * Track errors and crashes
  * Monitor performance (CPU/memory)
* Tools:

  * **Python logging**
  * **Sentry** or **New Relic** for error tracking
  * **CloudWatch / Stackdriver** for cloud deployments

---

## **11.8 Common Mistakes in Deployment**

* Forgetting to **update requirements.txt**
* Exposing secrets in code
* Not opening firewall/ports
* Not handling environment differences (Python version, OS)
* Running Streamlit in debug mode in production

---

## **11.9 Best Practices for Deployment**

1. Use `requirements.txt` to pin dependencies
2. Use caching for performance optimization
3. Separate secrets from code
4. Use Docker for portability and scalability
5. Monitor app performance and errors
6. Test deployment in a staging environment first
7. Set proper page config (`st.set_page_config`)

---

## **11.10 Interview Questions (Deployment)**

1. **Q:** How do you deploy a Streamlit app on Streamlit Cloud?
   **A:** Push code to GitHub, then connect repository in Streamlit Cloud; it handles dependencies and hosting.

2. **Q:** How do you run a Streamlit app inside Docker?
   **A:** Create a Dockerfile, copy app code, install dependencies, expose port 8501, run `streamlit run main.py`.

3. **Q:** How can you keep API keys secure during deployment?
   **A:** Use secrets management or environment variables; never hard-code in code.

4. **Q:** Which port does Streamlit use by default?
   **A:** Port 8501

5. **Q:** How can you deploy Streamlit on AWS EC2?
   **A:** Launch instance, install Python, upload app code, run Streamlit, open port 8501.

6. **Q:** How to handle multiple users in deployed Streamlit apps?
   **A:** Use `st.session_state` for per-user state; avoid global variables.

7. **Q:** How to monitor a production Streamlit app?
   **A:** Use Python logging, Sentry, CloudWatch, or other monitoring tools.

8. **Q:** Why use Docker for deployment?
   **A:** Provides consistent environment, portability, and scalability.

9. **Q:** What is the `Procfile` used for in Heroku deployment?
   **A:** It tells Heroku how to start the Streamlit app (`web: streamlit run main.py`).

10. **Q:** How do you handle large file uploads in deployed apps?
    **A:** Stream them in chunks, cache temporary results, avoid storing large files in memory.

---

# **Module 12: Streamlit Interview Questions & Answers**

---

## **12.1 Basics of Streamlit**

1. **Q:** What is Streamlit?
   **A:** Streamlit is an open-source Python library for building interactive, data-driven web apps with minimal code.

2. **Q:** How is Streamlit different from Flask or Django?
   **A:** Streamlit is **Python-first**, focuses on **data apps** with reactive widgets, no HTML/CSS required; Flask/Django are general web frameworks needing templates.

3. **Q:** How do you install Streamlit?
   **A:** `pip install streamlit`

4. **Q:** How do you run a Streamlit app?
   **A:** `streamlit run app.py`

5. **Q:** What is `st.write()`?
   **A:** A versatile function that can display text, numbers, dataframes, charts, Markdown, etc.

6. **Q:** What happens on every widget interaction?
   **A:** The **entire script reruns** from top to bottom.

7. **Q:** How do you set the page title and layout?
   **A:** `st.set_page_config(page_title="My App", layout="wide")`

8. **Q:** How can you display Markdown?
   **A:** `st.markdown("# Heading")`

9. **Q:** How do you display a dataframe?
   **A:** `st.dataframe(df)` or `st.table(df)`

10. **Q:** Can Streamlit handle real-time updates?
    **A:** Yes, using `st.empty()` or `st.experimental_rerun()` for dynamic updates.

---

## **12.2 Widgets & Interactivity**

11. **Q:** Name common input widgets.
    **A:** `st.button`, `st.slider`, `st.text_input`, `st.selectbox`, `st.radio`, `st.checkbox`, `st.date_input`, `st.file_uploader`

12. **Q:** How do you get input from a widget?
    **A:** Assign it to a variable.

    ```python
    age = st.slider("Select age", 0, 100)
    ```

13. **Q:** How to create a button click event?
    **A:**

    ```python
    if st.button("Click Me"):
        st.write("Button clicked")
    ```

14. **Q:** How do you create a multi-select dropdown?
    **A:** `st.multiselect("Select items", options=["A","B","C"])`

15. **Q:** Difference between `st.selectbox` and `st.radio`?
    **A:** `selectbox` is a dropdown, `radio` shows all options at once.

16. **Q:** How to display progress in Streamlit?
    **A:**

    ```python
    import time
    progress = st.progress(0)
    for i in range(100):
        time.sleep(0.1)
        progress.progress(i+1)
    ```

17. **Q:** How do you display images or videos?
    **A:** `st.image("image.png")`, `st.video("video.mp4")`

18. **Q:** How to update widgets dynamically?
    **A:** Use `st.session_state` to store and modify values.

19. **Q:** How do you take password input?
    **A:** `st.text_input("Password", type="password")`

20. **Q:** How to create tabs?
    **A:**

    ```python
    tab1, tab2 = st.tabs(["Tab 1","Tab 2"])
    with tab1:
        st.write("Content 1")
    ```

---

## **12.3 Layout & UI**

21. **Q:** How to use columns?
    **A:**

    ```python
    col1, col2 = st.columns(2)
    col1.write("Left")
    col2.write("Right")
    ```

22. **Q:** Difference between `st.container()` and `st.expander()`?
    **A:** `container` groups elements; `expander` allows collapsible sections.

23. **Q:** How to add sidebar widgets?
    **A:** Use `st.sidebar.*` functions

    ```python
    option = st.sidebar.selectbox("Select", ["A","B"])
    ```

24. **Q:** How to add a footer or custom HTML?
    **A:** Use `st.markdown(..., unsafe_allow_html=True)`

25. **Q:** How to make a responsive wide layout?
    **A:** `st.set_page_config(layout="wide")`

---

## **12.4 Caching & Performance**

26. **Q:** What is the purpose of caching in Streamlit?
    **A:** To **avoid recomputation** of expensive operations on reruns.

27. **Q:** Difference between `st.cache_data` and `st.cache_resource`?
    **A:** `st.cache_data` caches function results; `st.cache_resource` caches persistent objects like DB connections or ML models.

28. **Q:** How to expire cache automatically?
    **A:** Use `ttl` parameter in `@st.cache_data(ttl=3600)`

29. **Q:** What should not be cached?
    **A:** Mutable objects that can change outside the function or objects tied to user session data.

30. **Q:** How to cache API calls?
    **A:** Wrap API call function with `@st.cache_data` and pass parameters that affect the result.

---

## **12.5 State Management**

31. **Q:** How do you persist data across reruns?
    **A:** Use `st.session_state`

32. **Q:** How to initialize session variables?

    ```python
    if "counter" not in st.session_state:
        st.session_state.counter = 0
    ```

33. **Q:** How do you update session state on widget action?

    ```python
    if st.button("Increment"):
        st.session_state.counter += 1
    ```

34. **Q:** Can session_state store complex objects?
    **A:** Yes, dictionaries, lists, or custom objects.

35. **Q:** Difference between caching and session_state?
    **A:** Cache persists across sessions and reruns; session_state persists only for **a user session**.

---

## **12.6 Data Handling & File Operations**

36. **Q:** How to upload files in Streamlit?
    **A:** `st.file_uploader("Upload CSV", type="csv")`

37. **Q:** How to download data?
    **A:** `st.download_button("Download CSV", data=df.to_csv(), file_name="data.csv")`

38. **Q:** Can Streamlit handle images and binary files?
    **A:** Yes, using `st.file_uploader` with `type=["png","jpg","mp4"]` etc.

39. **Q:** How to handle large datasets efficiently?
    **A:** Use caching, chunked reads, and `st.dataframe` for partial display.

40. **Q:** How to visualize dataframes interactively?
    **A:** `st.dataframe(df)` supports sorting and filtering by default.

---

## **12.7 APIs, Databases & Integrations**

41. **Q:** How to connect to a database?
    **A:** Use DB libraries (`sqlite3`, `SQLAlchemy`) and cache connections with `st.cache_resource`.

42. **Q:** How to make HTTP API calls?
    **A:** Use `requests` or `httpx` and cache results with `st.cache_data`.

43. **Q:** How to handle authentication with APIs?
    **A:** Store API keys in `st.secrets` or environment variables; pass in headers.

44. **Q:** How to integrate ML models?
    **A:** Load model (pickle, joblib, or HuggingFace) and cache with `st.cache_resource` for performance.

45. **Q:** How do you prevent blocking long API calls?
    **A:** Use background processing or async calls outside main thread.

---

## **12.8 Multi-page Apps**

46. **Q:** How do you create multi-page apps in Streamlit?
    **A:** Use `pages/` folder with separate Python files; Streamlit auto-detects them.

47. **Q:** How do you navigate between pages programmatically?
    **A:** Use `st.experimental_set_page()` (experimental API) or sidebar links.

48. **Q:** How to share data across pages?
    **A:** Use `st.session_state` or cache shared objects.

---

## **12.9 Advanced & Production Concepts**

49. **Q:** How do you handle secrets in production?
    **A:** Use `st.secrets`, environment variables, or cloud secret managers.

50. **Q:** How do you log events in Streamlit?
    **A:** Use Python `logging` module; integrate with Sentry for advanced monitoring.

51. **Q:** How do you manage multiple users?
    **A:** Use `st.session_state`; avoid global variables; implement authentication.

52. **Q:** How do you handle errors gracefully?
    **A:** Wrap code in `try/except` and show messages via `st.error()`

53. **Q:** How do you optimize performance for large datasets?
    **A:** Caching, lazy loading, filtering, and chunking data.

---

## **12.10 Deployment Questions**

54. **Q:** How do you deploy Streamlit on Streamlit Cloud?
    **A:** Connect GitHub repo, select main file; Cloud handles dependencies and hosting.

55. **Q:** How do you deploy Streamlit using Docker?
    **A:** Create Dockerfile, install dependencies, expose port 8501, and run `streamlit run main.py`.

56. **Q:** How do you deploy on AWS EC2?
    **A:** Launch instance, install Python, upload code, run Streamlit, open port 8501.

57. **Q:** What is the default Streamlit port?
    **A:** 8501

58. **Q:** How do you manage secrets in deployed apps?
    **A:** Use `st.secrets`, environment variables, or cloud secret managers.

59. **Q:** How do you monitor a deployed app?
    **A:** Use Python logging, Sentry, CloudWatch, or other monitoring tools.

60. **Q:** How to scale Streamlit apps for multiple users?
    **A:** Containerize with Docker/Kubernetes; optimize caching and session management.

---

# **Module 13: Streamlit Summary & Cheat Sheet**

---

## **13.1 Basics & Setup**

| Concept           | Command / Function                                                      | Description                     |
| ----------------- | ----------------------------------------------------------------------- | ------------------------------- |
| Install Streamlit | `pip install streamlit`                                                 | Install the library             |
| Run app           | `streamlit run app.py`                                                  | Launch Streamlit app            |
| Page config       | `st.set_page_config(page_title="App", layout="wide")`                   | Set title, layout, icon         |
| Display text      | `st.write()`, `st.text()`, `st.markdown()`                              | Show text, Markdown, or objects |
| Display dataframe | `st.dataframe(df)`, `st.table(df)`                                      | Interactive or static table     |
| Display chart     | `st.line_chart(df)`, `st.bar_chart(df)`, `st.pyplot(fig)`               | Built-in and Matplotlib charts  |
| Display media     | `st.image("img.png")`, `st.video("video.mp4")`, `st.audio("sound.mp3")` | Show images, video, audio       |

---

## **13.2 Widgets & Inputs**

| Widget          | Command                                | Returns                  |
| --------------- | -------------------------------------- | ------------------------ |
| Button          | `st.button("Click Me")`                | `True` on click          |
| Slider          | `st.slider("Label", min, max, step)`   | Selected value           |
| Text input      | `st.text_input("Enter")`               | User input string        |
| Number input    | `st.number_input("Enter")`             | Numeric value            |
| Selectbox       | `st.selectbox("Choose", options)`      | Selected option          |
| Multi-select    | `st.multiselect("Choose", options)`    | List of selected options |
| Radio           | `st.radio("Choose", options)`          | Single selection         |
| Checkbox        | `st.checkbox("Check")`                 | `True/False`             |
| Date input      | `st.date_input("Select date")`         | `datetime.date` object   |
| File uploader   | `st.file_uploader("Upload")`           | Uploaded file object     |
| Download button | `st.download_button("Download", data)` | Triggers download        |

---

## **13.3 Layout & UI Components**

| Feature         | Command                                                   | Notes                    |
| --------------- | --------------------------------------------------------- | ------------------------ |
| Sidebar         | `st.sidebar.*`                                            | Place widgets in sidebar |
| Columns         | `col1, col2 = st.columns(2)`                              | For side-by-side content |
| Tabs            | `tab1, tab2 = st.tabs(["T1","T2"])`                       | Multi-tab layout         |
| Container       | `with st.container(): ...`                                | Group elements           |
| Expander        | `with st.expander("More"):`                               | Collapsible section      |
| Status messages | `st.success()`, `st.warning()`, `st.error()`, `st.info()` | Feedback to users        |
| Progress bar    | `st.progress(50)`                                         | Show task progress       |
| Spinner         | `with st.spinner("Loading..."):`                          | Show spinner for tasks   |

---

## **13.4 Caching & Performance**

| Concept             | Command                                | Notes                                                   |
| ------------------- | -------------------------------------- | ------------------------------------------------------- |
| Cache function data | `@st.cache_data`                       | Cache results across reruns                             |
| Cache resources     | `@st.cache_resource`                   | Cache persistent objects like DB connections, ML models |
| Expire cache        | `@st.cache_data(ttl=3600)`             | Cache expires after TTL seconds                         |
| Avoid caching       | Mutable objects that change externally |                                                         |

**Tip:** Always use caching for heavy computations or API calls to improve performance.

---

## **13.5 State Management**

| Concept            | Command                             | Notes                         |
| ------------------ | ----------------------------------- | ----------------------------- |
| Session state init | `st.session_state["var"] = value`   | Persist data per user session |
| Update state       | `st.session_state.counter += 1`     | Modify on widget action       |
| Check existence    | `if "key" not in st.session_state:` | Initialize default values     |
| Share across pages | `st.session_state`                  | Works in multi-page apps      |

---

## **13.6 File Handling**

| Operation             | Command                                            | Notes                         |
| --------------------- | -------------------------------------------------- | ----------------------------- |
| Upload file           | `st.file_uploader("Upload CSV", type="csv")`       | Returns file object           |
| Download file         | `st.download_button("Download", data=df.to_csv())` | Allows users to download data |
| Display uploaded data | `pd.read_csv(uploaded_file)`                       | Use with pandas               |

---

## **13.7 APIs & Database Integration**

| Task                 | Command / Notes                                 |
| -------------------- | ----------------------------------------------- |
| API call             | `import requests; response = requests.get(url)` |
| Cache API call       | `@st.cache_data`                                |
| Database connection  | Use `sqlite3` or `SQLAlchemy`                   |
| Cache DB connections | `@st.cache_resource`                            |
| Secrets              | `st.secrets["API_KEY"]`                         |
| Authentication       | Basic via token validation or session_state     |

---

## **13.8 Multi-page Apps**

* **Folder structure:**

  ```
  my_app/
      app.py
      pages/
          page1.py
          page2.py
  ```
* Streamlit auto-detects pages in `pages/`.
* Share session state for cross-page data.

---

## **13.9 Deployment Cheat Sheet**

| Platform            | Steps / Commands                                                                         |
| ------------------- | ---------------------------------------------------------------------------------------- |
| **Streamlit Cloud** | Push to GitHub → Connect repo → Select main file                                         |
| **Docker**          | Create Dockerfile, `docker build -t app .`, `docker run -p 8501:8501 app`                |
| **AWS EC2**         | Launch instance, install Python, upload app, run `streamlit run main.py`, open port 8501 |
| **Heroku**          | `Procfile: web: streamlit run main.py --server.port=$PORT`, push code to Heroku          |
| **Secrets**         | `.streamlit/secrets.toml` or environment variables                                       |

---

## **13.10 Production Best Practices**

1. Use **requirements.txt** for dependencies.
2. Avoid hardcoding secrets; use `st.secrets`.
3. Cache heavy computations and API calls.
4. Use `st.session_state` for user-specific data.
5. Optimize layout and widget use for performance.
6. Log errors using Python `logging` or Sentry.
7. Test locally before deployment.
8. Use Docker for portability and scaling.

---

## **13.11 Quick Reference: Common Commands**

| Command                                | Use                           |
| -------------------------------------- | ----------------------------- |
| `st.write()`                           | Display text, data, or charts |
| `st.text_input()`                      | Single line text input        |
| `st.text_area()`                       | Multi-line input              |
| `st.slider()`                          | Select numeric value          |
| `st.checkbox()`                        | Toggle True/False             |
| `st.selectbox()`                       | Dropdown selection            |
| `st.multiselect()`                     | Multi-select options          |
| `st.radio()`                           | Single choice radio           |
| `st.button()`                          | Clickable button              |
| `st.file_uploader()`                   | Upload files                  |
| `st.download_button()`                 | Download files                |
| `st.dataframe()`                       | Interactive table             |
| `st.table()`                           | Static table                  |
| `st.line_chart()`                      | Plot line chart               |
| `st.bar_chart()`                       | Plot bar chart                |
| `st.map()`                             | Display map data              |
| `st.image()`                           | Show image                    |
| `st.video()`                           | Show video                    |
| `st.audio()`                           | Play audio                    |
| `st.progress()`                        | Show progress bar             |
| `st.spinner()`                         | Show loading spinner          |
| `st.success()/st.error()/st.warning()` | Display feedback              |
| `st.session_state`                     | Persistent user session data  |
| `@st.cache_data`                       | Cache function results        |
| `@st.cache_resource`                   | Cache persistent objects      |

---

