/*
Logs every C++ dynamic memory allocation (and every failed one) to stderr.

USAGE: include this header in exactly ONE .cpp file of the final executable.
(A replacement operator new must not be 'inline' and must be defined exactly
once in the program, so including it in a second .cpp file gives a
multiple-definition link error.)

What gets logged -- all four of these are replaced directly:
  - operator new  (size_t)               -- 'new T', and std::allocator
  - operator new[](size_t)               -- 'new T[n]'
  - operator new  (size_t, nothrow_t)    -- 'new (std::nothrow) T'
  - operator new[](size_t, nothrow_t)    -- 'new (std::nothrow) T[n]'
  The standard says the default array and nothrow versions forward to the
  plain one, but that can't be relied on: some builds of libc++ bind their
  own operator new[] to their own operator new, GCC's libstdc++ only
  forwards the nothrow forms from GCC 9 onwards, and with exceptions disabled
  a forwarded nothrow call can't turn a failure into nullptr.

Not logged: over-aligned allocations (operator new(size_t, align_val_t),
C++17), and direct calls to malloc/calloc/realloc. The default operator
delete functions are kept: on every implementation they release memory
obtained from malloc.

Exceptions disabled (-fno-exceptions, or MSVC without /EH): a failed plain
'new' logs the failure and then calls std::abort(), which is what the
standard libraries themselves do in that configuration.

Notes:
  - On Windows, replacement is per module: each EXE/DLL that has its own
    copy of the C runtime needs this included in one of its own .cpp files.
  - Include it from a .cpp file in the executable (or DLL) itself, not in a
    static library -- a linker may never pull an object file out of a static
    library just for operator new, since the C++ runtime already provides one.

SELF-TEST: compile this header on its own as a C++ source file with
TEST_MONITOR_ALLOCATIONS defined, and it becomes a complete test program:

    g++ -std=c++17 -x c++ -DTEST_MONITOR_ALLOCATIONS alloc_logger.hpp -o test_alloc
    cl /nologo /EHsc /std:c++17 /DTEST_MONITOR_ALLOCATIONS /Tp alloc_logger.hpp /Fe:test_alloc.exe

Each "---" heading should be followed by its own "Allocated N bytes" or
"Failed to allocate" line, and every failure test should print "(correct)".
*/

#ifndef TEST_MONITOR_ALLOCATIONS    // (avoids a "#pragma once in main file" warning in the self-test)
#   pragma once
#endif

#include <cstddef>      // size_t
#include <cstdio>       // fprintf
#include <cstdlib>      // malloc, abort
#include <new>          // bad_alloc, nothrow_t

namespace {

void *alloc_logger_allocate(std::size_t const n) noexcept
{
    void *const p = std::malloc(n ? n : 1u);

    std::fprintf(stderr, p ? "Allocated %zu bytes of memory.\n"
                           : "Failed to allocate %zu bytes.\n", n );

    return p;
}

} // namespace

void *operator new(std::size_t const n)
{
    void *const p = alloc_logger_allocate(n);

#if defined(__cpp_exceptions) || defined(__EXCEPTIONS) || defined(_CPPUNWIND)
    if ( nullptr == p ) throw std::bad_alloc{};
#else
    if ( nullptr == p ) std::abort();
#endif

    return p;
}

void *operator new[](std::size_t const n)
{
    return operator new(n);
}

void *operator new(std::size_t const n, std::nothrow_t const &) noexcept
{
    return alloc_logger_allocate(n);
}

void *operator new[](std::size_t const n, std::nothrow_t const &) noexcept
{
    return alloc_logger_allocate(n);
}

#ifdef TEST_MONITOR_ALLOCATIONS

#include <string>       // string
#include <vector>       // vector

int main()
{
    // Everything goes to stderr, the same as the logger, so the lines come
    // out in the right order
    std::fprintf(stderr, "--- new T\n");
    int *a = new int(42);
    delete a;

    std::fprintf(stderr, "--- new T[n]\n");
    int *b = new int[10];
    delete[] b;

    std::fprintf(stderr, "--- new (std::nothrow) T\n");
    int *c = new (std::nothrow) int;
    delete c;

    std::fprintf(stderr, "--- new (std::nothrow) T[n]\n");
    int *d = new (std::nothrow) int[7];
    delete[] d;

    std::fprintf(stderr, "--- std::vector<int>(100)\n");
    {
        std::vector<int> v(100);
    }

    std::fprintf(stderr, "--- std::string longer than the small-string buffer\n");
    {
        std::string s(100, 'x');
    }

    // Failure tests call the allocation functions directly: a new-expression
    // may reject an impossible array size by itself (std::bad_array_new_length)
    // before our operator new is ever reached. 'volatile' stops the compiler
    // from seeing the size at compile time.
    std::size_t volatile const huge = static_cast<std::size_t>(-1);

    std::fprintf(stderr, "--- failing operator new (nothrow)\n");
    void *e = ::operator new(huge, std::nothrow);
    std::fprintf(stderr, "returned %s\n", e ? "non-null (WRONG)" : "nullptr (correct)");

    std::fprintf(stderr, "--- failing operator new[] (nothrow)\n");
    void *f = ::operator new[](huge, std::nothrow);
    std::fprintf(stderr, "returned %s\n", f ? "non-null (WRONG)" : "nullptr (correct)");

#if defined(__cpp_exceptions) || defined(__EXCEPTIONS) || defined(_CPPUNWIND)
    std::fprintf(stderr, "--- failing operator new\n");
    try {
        void *g = ::operator new(huge);
        ::operator delete(g);
        std::fprintf(stderr, "no exception (WRONG)\n");
    }
    catch ( std::bad_alloc const & ) {
        std::fprintf(stderr, "caught std::bad_alloc (correct)\n");
    }

    std::fprintf(stderr, "--- failing operator new[]\n");
    try {
        void *h = ::operator new[](huge);
        ::operator delete[](h);
        std::fprintf(stderr, "no exception (WRONG)\n");
    }
    catch ( std::bad_alloc const & ) {
        std::fprintf(stderr, "caught std::bad_alloc (correct)\n");
    }
#endif

    std::fprintf(stderr, "--- done\n");
}

#endif // TEST_MONITOR_ALLOCATIONS
