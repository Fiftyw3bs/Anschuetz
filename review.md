# Code Review: LibraryDB

The original code contains several critical bugs and design flaws. After reviewing, I refactored it to be safe, correct, and maintainable. Below is an explanation of the issues found and how the refactored code resolves them.

1. **Memory Management (Leaks)**

Original problem: The map stored raw `Book*` pointers allocated with new, but the destructor was empty. Adding a book with an existing author overwrote the map entry without deleting the previous Book. Every addItem leaked memory.

Solution: `std::vector<Book>` stores objects directly, not pointers. Manual new/delete will be unnecessary, since memory is automatically managed by the container.

2. **Thread Safety and Data Races**

Original problem: findItemByAuthor checked `_LIBRARY.count(author)` without holding the mutex, creating a race window. The manual lock()/unlock() calls are not exception‑safe – if an exception occurs between them, the mutex stays locked forever.

Solution: All public methods acquire the mutex via boost::lock_guard, which is RAII‑based and releases the lock automatically on scope exit, even if an exception is thrown. The mutex is held for the entire duration of each operation, eliminating races.

3. **Iterator Invalidation in eraseByTitle**

Original problem: The loop called `_LIBRARY.erase(it)` and then ++it. After erasure, the iterator is invalid, and incrementing it is undefined behavior. This can lead to crashes or silent corruption.

Solution: The erase‑remove idiom should be used: `std::remove_if` shifts all non‑erased elements forward and returns an iterator to the new logical end, then vector::erase removes the range. This is safe, efficient, and clear.

4. Reserved Identifiers

Original problem: Names like `_AUTHOR`, `_MUTEX`, `_LIBRARY` (leading underscore followed by a capital letter) are reserved for the C++ implementation. Using them is undefined behavior.

Solution: All such names should be changed to conventional lowercase or trailing‑underscore forms: author, title, isbn10, isbn13, mutex_, library_.

5. Missing Includes

Original problem: The header used `std::string` but did not `#include <string>`. This could cause compilation errors depending on include order.

Solution: Add `#include <string>`, `vector`, and the necessary Boost headers.

6. Semantic Issues

Original problem: The map was keyed by author, meaning only one book per author could be stored. findItemByTitle iterated over the entire map and returned the *last* matching book, which is arbitrary and unexpected. There was no way for the caller to distinguish “book not found” from a valid book with empty fields.

Solution: A `std::vector<Book>` allows multiple books per author and per title. The find methods return the *first* matching book (deterministic). Callers can check whether the returned Book has an empty title or author to detect “not found”. (If desired, returning `std::optional<Book>` would be even clearer, but the original interface returns Book by value, so the refactored version maintains that contract.)

7. Copy Overhead

Original problem: `addItem(Book book)` passed by value, causing at least one unnecessary copy. The map insertion also copied the Book.

Solution: `addItem(const Book& book)` accepts a const reference, and `push_back` copies once (as needed). The container owns the copy.

8. Virual destructor

The should be the case when `LibraryDB` is meant to be inherited.

Solution: Make it non-virtual.

## Final Refactored Code

LibraryDB.h:

```c++
#ifndef LIBRARYDB_H
#define LIBRARYDB_H

#include <string>
#include <vector>
#include <boost/thread/mutex.hpp>
#include <boost/thread/lock_guard.hpp>

struct Book {
    std::string author;
    std::string title;
    std::string isbn10;
    std::string isbn13;
};

class LibraryDB {
public:
    LibraryDB() = default;
    ~LibraryDB() = default;

    LibraryDB(const LibraryDB&) = delete;
    LibraryDB& operator=(const LibraryDB&) = delete;

    void addItem(const Book& book);
    Book findItemByAuthor(const std::string& author) const;
    Book findItemByTitle(const std::string& title) const;
    void eraseByTitle(const std::string& title);

private:
    mutable boost::mutex mutex_;
    std::vector<Book> library_;
};

#endif
```

LibraryDB.cpp:

```c++
#include "LibraryDB.h"
#include <algorithm>

void LibraryDB::addItem(const Book& book) {
    boost::lock_guard<boost::mutex> lock(mutex_);
    library_.push_back(book);
}

Book LibraryDB::findItemByAuthor(const std::string& author) const {
    boost::lock_guard<boost::mutex> lock(mutex_);
    auto it = std::find_if(library_.begin(), library_.end(),
        [&](const Book& b) { return b.author == author; });
    return it != library_.end() ? *it : Book{};
}

Book LibraryDB::findItemByTitle(const std::string& title) const {
    boost::lock_guard<boost::mutex> lock(mutex_);
    auto it = std::find_if(library_.begin(), library_.end(),
        [&](const Book& b) { return b.title == title; });
    return it != library_.end() ? *it : Book{};
}

void LibraryDB::eraseByTitle(const std::string& title) {
    boost::lock_guard<boost::mutex> lock(mutex_);
    auto it = std::remove_if(library_.begin(), library_.end(),
        [&](const Book& b) { return b.title == title; });
    library_.erase(it, library_.end());
}
```