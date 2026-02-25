# 🌐 HttpHighlight

Bring color to your `.http` files in xed, gedit & other GtkSourceView editors.

## Features

- **HTTP Methods**: Highlights standard methods (GET, POST, PUT, DELETE, PATCH, etc.).
- **Headers**: Distinguishes between header names and values.
- **URLs**: Automatically detects and highlights URLs.
- **Variables**: Supports `@variable` syntax for environment variables (commonly used in .http files).
- **JSON Support**: Embedded JSON syntax highlighting for request bodies.
- **Comments**: Supports shell-style comments (`#`).

## Installation

### For User (Local)

Copy the `http.lang` file to your local GtkSourceView language specifications directory.

**For GtkSourceView 3.0 (xed, older gedit):**
```bash
mkdir -p ~/.local/share/gtksourceview-3.0/language-specs/
cp http.lang ~/.local/share/gtksourceview-3.0/language-specs/
```

**For GtkSourceView 4.0 (newer apps):**
```bash
mkdir -p ~/.local/share/gtksourceview-4/language-specs/
cp http.lang ~/.local/share/gtksourceview-4/language-specs/
```

### For System-wide Installation

```bash
sudo cp http.lang /usr/share/gtksourceview-3.0/language-specs/
# OR
sudo cp http.lang /usr/share/gtksourceview-4/language-specs/
```

## Usage

1. Open your text editor (e.g., xed).
2. Open a file with `.http` or `.rest` extension.
3. The syntax highlighting should apply automatically.
4. If not, select **HTTP** from the syntax highlighting menu (usually under *View -> Highlight Mode -> Others*).

## Example

```http
POST https://api.example.com/v1/users HTTP/1.1
Content-Type: application/json
Authorization: Bearer @my_token

{
    "username": "jdoe",
    "email": "jdoe@example.com",
    "active": true,
    "roles": ["admin", "editor"]
}
```

## Contributing

Feel free to submit issues or pull requests to improve the language definition.

## License

This project is licensed under the [MIT License](LICENSE).
