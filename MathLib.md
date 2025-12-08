# Math Library (MathLib)

> 🚧 **Note:** 3D support is planned for future versions. See Roadmap.md for details!

Graphite includes a built-in math library for 2D/3D visualization and scripting. It provides essential types and functions for geometry, plotting, and mathematical operations.

---

## Main Features
- 2D/3D point representation
- Color management for points
- Utility functions for geometry and math
- Easy integration with scripts

---

## Main Classes

### Point
Represents a point in 2D space with color.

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

## Example Usage

```cpp
Graphite::Math::Point p({0.5f, 0.5f}, {1.0f, 0.0f, 0.0f});
p.setPos({0.7f, 0.2f});
p.setColor({0.0f, 1.0f, 0.0f});
p.drawPoint();
```

---

## Extending MathLib
You can add your own math types and functions by creating packages or extending the library in your scripts.

See the API Reference and Examples for more details.
