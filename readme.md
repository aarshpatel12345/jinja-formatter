# Realtime Jinja Formatter

A simple, browser-based tool for formatting and beautifying messy Jinja2 templates mixed with HTML.

## Features

- **Real-time formatting** – As you type or paste, the formatted output updates instantly.
- **Proper indentation** for both Jinja control structures (`{% if %}`, `{% for %}`, `{% block %}`, etc.) and HTML tags.
- Correct handling of:
  - `{% else %}`, `{% elif %}`
  - `{% endif %}`, `{% endfor %}`, `{% endblock %}`, etc.
  - Nested blocks
  - Self-closing and inline HTML tags (no unnecessary indentation)
- Normalizes spacing inside Jinja tags (`{%`, `{{`, filters, etc.) for consistency.
- Collapses broken multi-line HTML tags into single lines for cleaner processing.
- One-click **Copy** button to copy the formatted output.
- Clean, dark-themed UI with side-by-side input/output view.

## How to Use

1. Open the `index.html` file in any modern web browser.
2. Paste your unformatted Jinja/HTML code into the left textarea ("Input").
3. The formatted version appears instantly on the right ("Formatted Output").
4. Click the **Copy** button to copy the clean code to your clipboard.

No server, no installation, no dependencies — works completely offline.

## Example

**Input:**
```jinja
<div>{%if user%}
<h1>Hello {{user.name}}</h1>
{%for item in items%}<p>{{item}}</p>{%endfor%}
{%else%}<p>No user</p>{%endif%}</div>
```

**Output:**
```jinja
<div>
    {% if user %}
        <h1>Hello {{ user.name }}</h1>
        {% for item in items %}
            <p>{{ item }}</p>
        {% endfor %}
    {% else %}
        <p>No user</p>
    {% endif %}
</div>
```

## Limitations

- Purely client-side; no advanced syntax validation.
- Assumes well-formed Jinja/HTML structure for best indentation results.
- Does not support advanced Jinja features like macros with complex nesting edge cases.

## License

MIT License – feel free to use, modify, and distribute.