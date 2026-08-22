#include <iostream>
#include <chrono>
#include <vector>
#include <memory>
#include <random>
#include <iomanip>



// ============================================================
// 1. Classic inheritance + virtual method Area()
// ============================================================
class Shape {
public:
    virtual ~Shape() = default;
    virtual double Area() const = 0;
};

class Square : public Shape {
    double side_;
public:
    explicit Square(double side) : side_(side) {}
    double Area() const override {
        return side_ * side_;
    }
};

class Rectangle : public Shape {
    double width_, height_;
public:
    Rectangle(double w, double h) : width_(w), height_(h) {}
    double Area() const override {
        return width_ * height_;
    }
};

// ============================================================
// 2. CRTP (Curiously Recurring Template Pattern)
// ============================================================
template <typename Derived>
class ShapeCRTP {
public:
    double Area() const {
        return static_cast<const Derived*>(this)->AreaImpl();
    }
};

class SquareCRTP : public ShapeCRTP<SquareCRTP> 
{
    double side_;
public:
    explicit SquareCRTP(double side) : side_(side) {}
    double AreaImpl() const {
        return side_ * side_;
    }
};

class RectangleCRTP : public ShapeCRTP<RectangleCRTP> 
{
    double width_, height_;
public:
    RectangleCRTP(double w, double h) : width_(w), height_(h) {}
    double AreaImpl() const {
        return width_ * height_;
    }
};

// ============================================================
// Simple clases without inheritance
//=============================================================
class SquareBare
{
    double side;
public:
    SquareBare() : side(0.0) {} 
    SquareBare(double s) : side(s) {} 
    double Area() const { return side * side; }
};

class RectangleBare
{
    double width, height;
public:
    RectangleBare() : width(0.0), height(0.0) {}  
    RectangleBare(double w, double h) : width(w), height(h) {} 
    double Area() const { return width * height; }
};
// ============================================================
// Benchmark
// ============================================================
constexpr size_t NUM_SHAPES = 1'000'000;
constexpr size_t NUM_ITERATIONS = 100;   // number of repeat

template <typename Func>
double measure_ms(Func&& f) {
    auto start = std::chrono::high_resolution_clock::now();
    f();
    auto end = std::chrono::high_resolution_clock::now();
    return std::chrono::duration<double, std::milli>(end - start).count();
}

int main() {
    std::mt19937 rng(42);
    std::uniform_real_distribution<double> dist(0.5, 10.0);

    // --- Preparing data (virtual) ---
    std::vector<std::unique_ptr<Shape>> shapes;
    shapes.reserve(NUM_SHAPES);
    for (size_t i = 0; i < NUM_SHAPES; ++i) {
        if (i % 2 == 0)
            shapes.push_back(std::make_unique<Square>(dist(rng)));
        else
            shapes.push_back(std::make_unique<Rectangle>(dist(rng), dist(rng)));
    }

    // --- Preparing data (virtual) splited in to 2 vectors without pointers---
    std::vector<Square> v_squares;
    std::vector<Rectangle> v_rectangles;
    v_squares.reserve(NUM_SHAPES / 2 + 1);
    v_rectangles.reserve(NUM_SHAPES / 2 + 1);
    for (size_t i = 0; i < NUM_SHAPES; ++i) {
        if (i % 2 == 0)
            v_squares.emplace_back(dist(rng));
        else
            v_rectangles.emplace_back(dist(rng), dist(rng));
    }

    // --- Preparing data (CRTP) ---
    // We are using 2 vectors because types are different
    std::vector<SquareCRTP> squares;
    std::vector<RectangleCRTP> rectangles;
    squares.reserve(NUM_SHAPES / 2 + 1);
    rectangles.reserve(NUM_SHAPES / 2 + 1);

    for (size_t i = 0; i < NUM_SHAPES; ++i) {
        if (i % 2 == 0)
            squares.emplace_back(dist(rng));
        else
            rectangles.emplace_back(dist(rng), dist(rng));
    }

    // --- Preparing data, simple classes ---
    // We are using 2 vectors because types are different
    std::vector<SquareBare> squaresBare;
    std::vector<RectangleBare> rectanglesBare;
    squaresBare.reserve(NUM_SHAPES / 2 + 1);
    rectanglesBare.reserve(NUM_SHAPES / 2 + 1);

    for (size_t i = 0; i < NUM_SHAPES; ++i) {
        if (i % 2 == 0)
            squaresBare.emplace_back(dist(rng));
        else
            rectanglesBare.emplace_back(dist(rng), dist(rng));
    }

    // ========================================================
    // 1. Benchmark of virtual methods in single vector
    // ========================================================
    volatile double sink = 0.0;   // zapobiega optymalizacji

   double time_virtual = measure_ms([&] {
        for (size_t iter = 0; iter < NUM_ITERATIONS; ++iter) {
            double sum = 0.0;
            for (const auto& s : shapes) {
                sum += s->Area();
            }
            sink = sum;
        }
        });
    // ========================================================
    // 1a. Benchmark of virtual methods without pointers,
    // in 2 verctors to enable compiler's potimization
    // ========================================================

    double time_virtual_splited = measure_ms([&] {
        for (size_t iter = 0; iter < NUM_ITERATIONS; ++iter) {
            double sum = 0.0;
            for (const auto& s : v_squares) {
                sum += s.Area();
            }
            for (const auto& s : v_rectangles) {
                sum += s.Area();
            }
            sink = sum;
        }
        });

    // ========================================================
    // 2. Benchmark CRTP
    // ========================================================
    double time_crtp = measure_ms([&] {
        for (size_t iter = 0; iter < NUM_ITERATIONS; ++iter) {
            double sum = 0.0;
            for (const auto& s : squares) {
                sum += s.Area();          // wywołanie przez CRTP
            }
            for (const auto& r : rectangles) {
                sum += r.Area();
            }
            sink = sum;
        }
        });


    // ========================================================
    // 3. Benchmark simple classes
    // ========================================================
    double time_bare = measure_ms([&] {
        for (size_t iter = 0; iter < NUM_ITERATIONS; ++iter) {
            double sum = 0.0;
            for (const auto& s : squaresBare) {
                sum += s.Area();  
            }
            for (const auto& r : rectanglesBare) {
                sum += r.Area();
            }
            sink = sum;
        }
        });

    // ========================================================
    // Results
    // ========================================================
    std::cout << std::fixed << std::setprecision(3);
    std::cout << "Number of shapes : " << NUM_SHAPES << "\n";
    std::cout << "Iterations       : " << NUM_ITERATIONS << "\n\n";

    std::cout << "Virt. single vect. : " << time_virtual << " ms\n";
    std::cout << "Virt. 2 vectors    : " << time_virtual_splited << " ms\n";
    std::cout << "CRTP               : " << time_crtp << " ms\n";
    std::cout << "Simple classes     : " << time_bare << " ms\n\n";

    std::cout << "Acceleration comparison\n\n";

    std::cout << "Gain from CRTP compared to virtual             : "
        << time_virtual / time_crtp << "x\n";

    std::cout << "Gain from split. in 2 vec. and remove pointers : "
        << time_virtual / time_virtual_splited << "x\n";

    std::cout << "CRTP compared to no pointers virtual           : "
        << time_virtual_splited / time_crtp << "x\n";

    std::cout << "Gain from simple classes compared to virtual   : "
        << time_virtual / time_bare << "x\n";

    std::cout << "Simple classes compared to CRTP                : "
        << time_crtp / time_bare << "x\n";

    // Use of sink to prevent remove of code by a compiler
    if (sink == 0.0) std::cout << " (sink)\n";

    return 0;
}
