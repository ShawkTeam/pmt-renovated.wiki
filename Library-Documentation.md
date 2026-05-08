## libpartition_map library
`libpartition_map` provides a C++ interface to manage, query, and manipulate disk partitions programmatically. It is built on top of `libhelper`.

---

### Macros
There aren't many macros.

```c++
// You can take a look also at PMT functions for usage examples...
// Definitely use this when using lambdas with do***
#define COMMON_LAMBDA_PARAMS                                                   \
  (const std::string &partition, const PartitionMap::BasicInf props)

auto func = [] COMMON_LAMDA_PARAMS -> bool { /* Code... */ };
```


### Namespaces

#### PartitionMap

Main namespace of the library. Contains all core types, builder classes, and utilities.

```c++
#include <libpartition_map/lib.hpp>
```

---

### Types

#### `Info`

Represents a single partition entry.

| Member  | Type          | Description          |
| ------- | ------------- | -------------------- |
| `name`  | `std::string` | Partition name       |
| `props` | struct        | Partition properties |

```c++
struct _entry {
  std::string name;
  struct {
    uint64_t size;
    bool isLogical;
  } props;
};
```

---

#### `BasicInfo`

Minimal information about a partition.

| Member      | Type       | Description            |
| ----------- | ---------- | ---------------------- |
| `size`      | `uint64_t` | Partition size         |
| `isLogical` | `bool`     | Logical partition flag |

---

#### Aliases

| Alias              | Type                          |
| ------------------ | ----------------------------- |
| `Partition_t`      | `_entry`                      |
| `Map_t`            | `basic_partition_map`         |
| `BuildMap` / `Map` | `basic_partition_map_builder` |
| `BasicInf`         | `_returnable_entry`           |
| `Info`             | `_entry`                      |
| `Error`            | `Helper::Error`               |

---

### Classes

#### Map_t
Core partition map type. `Map_t` is alias of `basic_partition_map`.

##### Overview

```c++
PartitionMap::Map_t myMap;
```

* Supports insertion, merging, clearing, and queries etc...
* Provides **for-each support** via `iterator` and `constant_iterator`:

```c++
for (const auto &entry : myMap) {
  std::cout << entry.first << " size: " << entry.second.size << " logical: " << entry.second.isLogical << std::endl;
}
```

> Note: Direct use of `iterator` and `constant_iterator` is typically unnecessary; use range-based for loops.

##### Members
- `_entry *_data`: Pointer to internal array of partitions.
- `size_t _count, _capacity`: Internal counters.

##### Methods
- `insert(name, size, logical)`: Insert a partition.
- `merge(other)`: Merge another map.
- `clear()`: Clear all entries.
- `get_size(name)`, `is_logical(name)`, `get_all(name)`: Retrieve partition info.
- `find(name)`, `find_(name)`: Check existence.
- `size()`, `empty()`: Map size and empty check.

##### Operators
- `operator std::vector<Info>()`: Returns list as vector<Info>.
- `operator int()`: Returns partition count.
- `operator bool()`: Success check (whether it is not empty).
- `operator=(&map)`: Equal operator.
- `operator!()`: Failure check (whether it is empty).
- `operator()(path)`: Build map from path.
- `Info operator[](index)`: Return the information of the section in the input index in the Info structure.
- `BasicInf operator[](name)`: Return the input section name information in the BasicInfo structure.

---

#### BuildMap 
Interface to build and query partition maps. `BuildMap` is alias of `basic_partition_map_builder`.

##### Members
- `Map_t _current_map`: Current map.
- `std::string _workdir`: Search directory.
- `bool _any_generating_error, _map_builded`: Status flags.

##### Core Methods
- `readDirectory(path)`: Build map from a directory.
- `readDefaultDirectories()`: Build map from default `/dev` entries.
- `getAll()`: Returns the current `Map_t` map.
- `get(name)`: Returns optional info `(size, isLogical)`.
- `getLogicalPartitionList()`, `getPhysicalPartitionList()`, `getPartitionList()`: Return partition lists.
- `getRealLinkPathOf(name)`, `getRealPathOf(name)`: Returns path.
- `hasPartition(name)`, `isLogical(name)`, `sizeOf(name)`, `empty()`: Info queries.
- `copyPartitionsToVector(vec)`, `copyLogicalPartitionsToVector(vec)`, `copyPhysicalPartitionsToVector(vec)`: Copy lists to vectors.

##### doFor*** Methods
- `doForAllPartitions(func)`
- `doForPhysicalPartitions(func)`
- `doForLogicalPartitions(func)`
- `doForPartitionList(list, func)`

##### Operators
- `operator*()`: Returns reference to internal map.
- `operator std::vector<Info>()`: Returns list as vector<Info>.
- `operator int()`: Returns partition count.
- `operator std::string()`: Returns working directory.
- `operator bool()`: Success check.
- `operator!()`: Failure check.
- `operator()(path)`: Build map from path.
- `Info operator[](index)`: Return the information of the section in the input index in the Info structure.
- `BasicInf operator[](name)`: Return the input section name information in the BasicInfo structure.

##### Example Usage

```c++
#include <libpartition_map/lib.hpp>
#include <iostream>
#include <vector>
#include <list>
#include <string>

int main() {
  try {
    // -------------------------------
    // Builder usage
    // -------------------------------
    PartitionMap::BuildMap builder; // Reads default dirs

    // Build map from default directories
    if (!builder.readDefaultDirectories()) {
      std::cerr << "Failed to read default directories.\n";
      return 1;
    }

    // Build map from a specific directory
    if (!builder.readDirectory("/dev/block/by-name")) {
      std::cerr << "Failed to read /dev/block/by-name\n";
    }

    // -------------------------------
    // Accessing the map
    // -------------------------------
    PartitionMap::Map_t map = *builder;

    // Check if a partition exists
    if (builder.hasPartition("boot")) {
      std::cout << "Partition boot exists\n";
    }

    // Check if a partition is logical
    if (builder.isLogical("system")) {
      std::cout << "Partition system is logical\n";
    }

    // Get partition size
    uint64_t size = builder.sizeOf("boot");
    std::cout << "Size of boot: " << size << " bytes\n";

    // Get partition info (size + logical)
    auto partInfo = builder.get("boot");
    if (partInfo) {
      std::cout << "boot - size: " << partInfo->first
                << ", logical: " << (partInfo->second ? "yes" : "no") << "\n";
    }

    // Get lists
    auto allParts = builder.getPartitionList();
    auto logicalParts = builder.getLogicalPartitionList();
    auto physicalParts = builder.getPhysicalPartitionList();

    if (allParts) {
      std::cout << "All partitions:\n";
      for (const auto &p : *allParts)
        std::cout << "  " << p << "\n";
    }

    if (logicalParts) {
      std::cout << "Logical partitions:\n";
      for (const auto &p : *logicalParts)
        std::cout << "  " << p << "\n";
    }

    if (physicalParts) {
      std::cout << "Physical partitions:\n";
      for (const auto &p : *physicalParts)
        std::cout << "  " << p << "\n";
    }

    // -------------------------------
    // Lambda examples
    // -------------------------------
    builder.doForAllPartitions([](const std::string &name, PartitionMap::BasicInf info) {
      std::cout << "Partition: " << name
                << " size: " << info.size
                << " logical: " << (info.isLogical ? "yes" : "no") << "\n";
      return true;
    });

    builder.doForPhysicalPartitions([](const std::string &name, PartitionMap::BasicInf info) {
      std::cout << "[Physical] " << name << "\n";
      return true;
    });

    builder.doForLogicalPartitions([](const std::string &name, PartitionMap::BasicInf info) {
      std::cout << "[Logical] " << name << "\n";
      return true;
    });

    std::vector<std::string> partitionVec;
    builder.copyPartitionsToVector(partitionVec);

    std::cout << "Copied partitions to vector:\n";
    for (auto &p : partitionVec)
      std::cout << "  " << p << "\n";

    // -------------------------------
    // Map operators
    // -------------------------------
    int count = map;
    std::cout << "Total partitions: " << count << "\n";

    std::vector<PartitionMap::Info> infoVec = map;
    for (auto &info : infoVec) {
      std::cout << "Partition: " << info.name
                << " size: " << info.props.size
                << " logical: " << (info.props.isLogical ? "yes" : "no") << "\n";
    }

    // -------------------------------
    // For-each support (iterator)
    // -------------------------------
    for (auto &[name, props] : map) {
      std::cout << "[Iterator] " << name
                << " size: " << props.size
                << " logical: " << (props.isLogical ? "yes" : "no") << "\n";
    }

  } catch (const PartitionMap::Error &e) {
    std::cerr << "PartitionMap error: " << e.message() << "\n";
  }

  return 0;
}

```

> Note: `PartitionMap::Error` can be thrown, so always wrap operations in try-catch blocks.

---

### Constants

#### PartitionMap::Extras::FileSystemMagic

```c++
constexpr uint64_t EXTFS_FS = 0xEF53;
constexpr uint64_t F2FS_FS = 0xF2F52010;
constexpr uint64_t EROFS_FS = 0xE0F5E1E2;
constexpr uint64_t EXFAT_FS = 0x5441465845;
// ... and more
```

#### PartitionMap::Extras::AndroidMagic

```c++
constexpr uint64_t BOOT_IMAGE = 0x2144494F52444E41;
constexpr uint64_t VBOOT_IMAGE = 0x544F4F4252444E56;
constexpr uint64_t LK_IMAGE = 0x00006B6C;
// ... and more
```

> There are also maps that keep these ready.
```c++
extern std::map<uint64_t, std::string> FileSystemMagicMap;
extern std::map<uint64_t, std::string> AndroidMagicMap;
extern std::map<uint64_t, std::string> MagicMap;
```

---

### Compling and linking
If you're using CMake in your project, you can include it directly with `add_subdirectory`. Both the static and shared libraries will be compiled.

```cmake
# Include required libhelper library
add_subdirectory(srclib/libhelper)
add_subdirectory(srclib/libpartition_map)

# Usage example
add_executable(main main.cpp)
target_link_libraries(main PRIVATE partition_map_shared) # use partition_map_static if you want link static library
```

If you're going to use it prebuilt, you can find it in the PMT releases. Or you can compile it separately... WARNING: PMT releases only include builds for ARM.

---