# Calculator Service ROS 2 Package

## Overview

This ROS 2 package, `calculator_srv2`, implements a simple calculator service using custom ROS 2 service messages. It demonstrates how to define, implement, and use custom service interfaces in Python with ROS 2 (Jazzy). The package includes both a service node (`calculator_server`) that performs arithmetic operations, and a client node (`calculator_client`) that sends requests to the service interactively.

The calculator supports the four basic arithmetic operations: addition (`+`), subtraction (`-`), multiplication (`*`), and division (`/`). It handles invalid operations and division-by-zero errors gracefully by returning error messages.

---

## Features

- Custom ROS 2 service message definition (`Calc.srv`) for requests and responses.
- Python-based service node implementing the calculator logic.
- Python-based client node for sending requests interactively.
- Example of asynchronous client-server communication in ROS 2.
- Proper error handling and validation of requests.
- Easily extendable for more complex calculations or other operations.

---

## Package Structure

```
calculator_srv2/
├── CMakeLists.txt              # Build instructions using ament_cmake
├── package.xml                 # ROS 2 package manifest
├── srv/
│   └── Calc.srv               # Service definition file for calculator requests
├── calculator_srv/             # Python package directory
│   ├── __init__.py
│   ├── calculator_server.py    # Service node implementation
│   └── calculator_client.py    # Client node implementation
├── include/                   # Header files (if any C++ code added)
└── src/                       # Source code (optional for Python-only)
```

---

## Service Definition

The `Calc.srv` file defines the request and response structure:

```
float64 a
float64 b
string op
---
float64 result
string error
```

- **Request:**
  - `a`: first operand (floating point)
  - `b`: second operand (floating point)
  - `op`: operator as a string (`+`, `-`, `*`, `/`)

- **Response:**
  - `result`: computed floating-point result
  - `error`: error message string, empty if no error

---

## How to Build

1. Clone or download this repository inside your ROS 2 workspace `src` folder:

   ```bash
   cd ~/ros2_ws/src
   git clone https://github.com/ariegweomamerie/calculator-service-ros2.git
   ```

2. Build the workspace using `colcon`:

   ```bash
   cd ~/ros2_ws
   colcon build --packages-select calculator_srv2
   ```

3. Source the workspace overlay:

   ```bash
   source install/setup.bash
   ```

---

## How to Run

### Run the calculator service node

```bash
ros2 run calculator_srv2 calculator_server
```

The service will start and wait for requests.

---

### Run the calculator client node

In a separate terminal (source your workspace first):

```bash
ros2 run calculator_srv2 calculator_client
```

You will be prompted to enter operations, e.g.:

```
Enter operation (e.g., 5 + 3) or 'q' to quit: 10 / 2
Result: 5.0
Enter operation (e.g., 5 + 3) or 'q' to quit:
```

To quit, simply type `q`.

---

## Error Handling

- If you enter an invalid operator (anything other than `+`, `-`, `*`, `/`), the server returns an error message.
- Division by zero is caught and an appropriate error is returned.
- Client displays any error messages received from the server.

---

## Dependencies

- ROS 2 Jazzy (tested with Python 3.12)
- `rclpy` Python client library
- `ament_cmake` build system

Make sure your ROS 2 environment is correctly sourced before building and running.

---

## Extending This Package

- Add support for more operators or complex expressions.
- Implement additional service nodes for other calculations.
- Add unit tests for service and client nodes.
- Convert service definitions to use `.idl` files for ROS 2 best practices.
- Port the service node to C++ for performance.

---

## Troubleshooting

- If you get errors related to missing Python extensions or modules (e.g., `rclpy._rclpy_pybind11`), make sure your ROS 2 environment is properly sourced, and avoid mixing Conda or other Python environments.
- Always source your workspace’s `install/setup.bash` after building.
- Check your package dependencies in `package.xml` and `CMakeLists.txt`.

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## Author

Ap Omamerie Ariegwe  
Email: ariegweomamerie@gmail.com  
GitHub: [ariegweomamerie](https://github.com/ariegweomamerie)  

---

Thank you for checking out this project! Feel free to contribute or raise issues for improvements.
