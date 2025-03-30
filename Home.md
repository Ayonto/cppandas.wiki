# cppandas Documentation

## Introduction
cppandas is a lightweight C++ library for handling tabular data, inspired by Python's pandas. It provides basic functionalities for loading, manipulating, and displaying data from CSV files.

## Installation
To use CppPandas, include the `cppandas.h` and `cppandas.cpp` files in your project and compile them with your C++ program.

```cpp
#include "cppandas.h"
```

## Usage

### Creating a DataFrame
You can create a DataFrame manually using a map of column names to vectors of values.

```cpp
std::map<std::string, std::vector<std::string>> data = {
    {"Name", {"Alice", "Bob", "Charlie"}},
    {"Age", {"25", "30", "35"}}
};
DataFrame df(data);
df.show_frame();
```

### Reading from a CSV File

```cpp
DataFrame df;
df.read_csv("data.csv");
df.show_frame();
```

### Displaying Data

```cpp
df.head(5); // Show first 5 rows
```

### Accessing a Column

```cpp
std::vector<std::string> ages = df["Age"];
```

### Converting to a Vector

```cpp
std::vector<std::vector<int>> matrix = df.to_vector<int>({"Age"});
```

### Handling Missing Data

```cpp
df.dropna();  // Remove rows with NaN values
df.fillna("0");  // Replace NaN values with "0"
```

### Dropping Columns

```cpp
df.drop_col("Age");
df.drop_col({"Name", "Age"});
```

## API Reference

### `DataFrame()`
- Default constructor.

### `DataFrame(std::map<std::string, std::vector<std::string>> data)`
- Constructs a DataFrame from a map of column names to vectors.

### `void read_csv(const std::string& filename)`
- Loads data from a CSV file.

### `void head(int n = 5) const`
- Displays the first `n` rows.

### `std::vector<std::string> operator[](const std::string& col_name) const`
- Returns the values of a column as a vector.

### `template<typename type> std::vector<std::vector<type>> to_vector(const std::vector<std::string>& cols)`
- Converts selected columns to a 2D vector of the specified type.

### `void show_frame() const`
- Prints the entire DataFrame.

### `void dropna()`
- Removes rows containing NaN values.

### `void fillna(const std::string& value)`
- Replaces NaN values with a specified value.

### `void drop_col(std::string label)`
- Removes a column by name.

### `void drop_col(std::vector<std::string> labels)`
- Removes multiple columns.

### `void drop_col(std::initializer_list<std::string> labels)`
- Removes multiple columns using an initializer list.

## License
cppandas is under the MIT License.


