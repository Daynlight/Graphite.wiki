
# Graphite API Reference

> 🚧 **Note:** More API features (UI, 3D, package manager) are planned! See Roadmap.md for details.

## Overview
Graphite is a C++ math visualization app using dynamic script loading via DLL/shared libraries. Users write scripts that implement a standard interface, allowing runtime swapping and safe execution.

---

## Main Script Interface

All user scripts must implement the following interface:

```cpp
class ScriptInterface {
public:
	virtual ~ScriptInterface() = default;
	virtual void Init() = 0;     // Called once at startup
	virtual void Update() = 0;   // Called every frame
	virtual void Draw() = 0;     // Called every frame for rendering
	virtual void Destroy() = 0;  // Called before unloading
};
```

**Export functions for DLL:**
```cpp
extern "C" ScriptInterface* SCRIPT_API GetScript();
extern "C" void SCRIPT_API DeleteScript(ScriptInterface* script);
```

---

## Math Library

### Point

```cpp
namespace Graphite::Math {
	class Point {
		Point(std::array<float, 2> pos, std::array<float, 3> color);
		std::array<float, 2> getPos();
		void setPos(std::array<float, 2> pos);
		std::array<float, 3> getColor();
		void setColor(std::array<float, 3> color);
		void drawPoint();
	};
}
```

---

## Flags

- `-h` / `--help`: Show help
- `-i` / `--init`: Initialize default files
- `-s` / `--sandbox`: Enable sandbox mode (safe script execution)
- `-v` / `-d` / `--verbose` / `--debug`: Enable verbose/debug output

---

## Renderer

```cpp
class AppRenderer {
	AppRenderer();
	~AppRenderer();
	bool isRunning();
	template<typename F> void renderFrame(F&& fun);
};
```

---

## Script Lifecycle

- **Init**: Setup points, variables, etc.
- **Update**: Logic per frame
- **Draw**: Render points/objects
- **Destroy**: Cleanup resources

---

## Example Script

```cpp
class Script : ScriptInterface {
	Graphite::Math::Point points[SAMPLES];
	void Init() { /* ... */ }
	void Update() { /* ... */ }
	void Draw() { /* ... */ }
	void Destroy() { /* ... */ }
};
```

---

## DLL Loading

- Scripts are compiled to shared libraries (`Graphite.so`)
- Loaded/unloaded at runtime via `dlopen`, `dlsym`, `dlclose`
- Functions: `GetScript`, `DeleteScript`

---

## Error Handling

- Use sandbox mode for safer script editing
- Always clean up in `Destroy()`
- Verbose mode for debugging output

---

If you want more detail for any section, let me know which part to expand!