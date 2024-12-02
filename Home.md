### **Technical Design Document v0.001**

---

#### **Project Name**: OpenAI Tool Orchestrator

#### **Document Version**: 1.0

---

### **1. Overview**

The OpenAI Tool Orchestrator is a Python package designed to simplify the dynamic orchestration of tools for workflows powered by OpenAI's Large Language Models (LLMs). It enables dynamic execution of tasks based on user instructions by leveraging registered tools and integrating enterprise-specific tools dynamically. The package is open-source and configurable, making it suitable for diverse enterprise use cases.

---

### **2. Goals and Non-Goals**

#### **Goals:**
1. Create a flexible and extensible framework for orchestrating tools dynamically.
2. Enable seamless integration with OpenAI LLMs for task breakdown and step-by-step execution.
3. Allow enterprises to register and use custom tools for their specific needs.
4. Publish the package on PyPI for public use.
5. Provide robust error handling, logging, and configurability.

#### **Non-Goals:**
1. Custom tool implementation for specific enterprises (users will define their tools).
2. Handling high concurrency or distributed workflows (designed for single-node execution).

---

### **3. Functional Requirements**

1. **Tool Registration and Execution**:
   - Register tools dynamically.
   - Support tool execution with clearly defined inputs and outputs.

2. **Dynamic LLM Orchestration**:
   - Use OpenAI LLM to determine the sequence of tool execution.
   - Provide current workflow state to the LLM for context-aware decisions.

3. **External Tool Integration**:
   - Allow enterprises to add tools dynamically by specifying a directory.

4. **Package Configurability**:
   - Enable configuration of API keys, model types, and custom tool directories.

5. **Error Handling**:
   - Gracefully handle errors during tool execution.
   - Log errors and continue execution where possible.

---

### **4. Technical Architecture**

#### **4.1. High-Level Architecture**

1. **Core Components**:
   - **Orchestrator**: Manages the workflow, interacts with the LLM, and executes tools dynamically.
   - **Tools**: Individual tools registered in a global registry, each performing a specific operation.

2. **Data Flow**:
   - User Instruction → Orchestrator → LLM → Determine Tool → Tool Execution → Result → Repeat until Complete.

3. **External Tool Integration**:
   - Dynamically loads Python scripts from a configurable directory and registers them as tools.

---

#### **4.2. Component Diagram**

```plaintext
+-------------------+
|   User Input      |
+-------------------+
          |
          v
+-------------------+
|   LLM Orchestrator|
| - Tool Selection  |
| - Execution Mgmt  |
+-------------------+
          |
          v
+-------------------+         +-------------------+
|    Tools Module   | <-----> | External Tools    |
| - Search          |         | - CustomTool1     |
| - Data            |         | - CustomTool2     |
| - HTMLTable       |         +-------------------+
| - HTMLToPDF       |
| - Email           |
+-------------------+
```

---

### **5. Implementation Details**

#### **5.1. Core Modules**

1. **Orchestrator Module (`orchestrator.py`)**:
   - Manages the workflow.
   - Interacts with OpenAI LLM to determine tool execution steps.
   - Maintains the state of the workflow.
   - Dynamic loading of tools from the registry or external directory.

2. **Tools Module (`tools.py`)**:
   - Implements individual tools such as `Search`, `Data`, `HTMLTable`, `HTMLToPDF`, and `Email`.
   - Registers tools in a global registry for easy access.
   - Supports dynamic loading of external tools.

3. **Templates (`templates/`)**:
   - Stores reusable templates, such as the HTML table template.

---

#### **5.2. APIs**

1. **Orchestrator Class**:
   - `__init__(api_key, model, tools_directory)`: Initializes the orchestrator.
   - `execute_task(user_instruction)`: Executes a task step-by-step.
   - `determine_next_step(user_instruction, current_state)`: Determines the next tool and inputs using OpenAI LLM.

2. **Tool Registration**:
   - `register_tool(name=None)`: Decorator to register a tool.
   - `load_external_tools(tools_directory)`: Loads external tools dynamically.

---

#### **5.3. Key Classes**

1. **LLMOrchestrator**:
   - **Purpose**: Manages workflow execution by interacting with LLMs and executing tools.
   - **Key Methods**:
     - `call_llm(prompt)`: Makes a call to the OpenAI API.
     - `determine_next_step(user_instruction, current_state)`: Determines the next tool and its inputs.
     - `execute_task(user_instruction)`: Executes tasks iteratively.

2. **ToolBase**:
   - **Purpose**: Base class for all tools.
   - **Key Methods**:
     - `run(*args, **kwargs)`: Abstract method to be implemented by tools.

3. **Tools**:
   - **Examples**:
     - `FuzzySearch`: Performs fuzzy search for company names.
     - `CompanyData`: Retrieves financial data for a company using CIN.
     - `HTMLTable`: Generates HTML tables.
     - `HTMLToPDF`: Converts HTML to PDF.
     - `Email`: Sends emails with attachments.

---

### **6. External Tool Integration**

1. **Loading Mechanism**:
   - External tools are Python scripts stored in a directory.
   - The orchestrator loads these tools dynamically at runtime using `importlib`.

2. **Example**:
   - Enterprise defines a tool `custom_tool.py`:
     ```python
     from openai_tool_orchestrator.tools import register_tool

     @register_tool(name="CustomTool")
     class CustomTool:
         def run(self, custom_arg):
             return f"Processed {custom_arg}"
     ```
   - The orchestrator loads this tool when initialized with the tools directory.

---

### **7. Configuration**

1. **API Keys**:
   - Stored in environment variables or passed as arguments.

2. **Tools Directory**:
   - Specified during orchestrator initialization.

3. **Model Configuration**:
   - OpenAI model type configurable via `model` parameter.

---

### **8. Error Handling**

1. **Tool Execution Errors**:
   - Caught and logged; execution continues for remaining steps.

2. **LLM Errors**:
   - Retries once on failure; logs the error if retries fail.

3. **Validation**:
   - Inputs and outputs validated for each tool.

---

### **9. Testing**

1. **Unit Tests**:
   - Test individual tools with predefined inputs and outputs.

2. **Integration Tests**:
   - Validate end-to-end workflows using `execute_task`.

3. **Mocking LLM Calls**:
   - Mock OpenAI API responses to test orchestrator logic.

---

### **10. Publishing and Open Source**

1. **License**:
   - Use an MIT license for permissive usage.

2. **PyPI Release**:
   - Automate builds using GitHub Actions or similar CI/CD tools.
   - Ensure tests pass before release.

3. **Documentation**:
   - Include a detailed README with examples and contribution guidelines.

---

### **11. Future Enhancements**

1. **Concurrency**:
   - Add support for parallel tool execution.

2. **Custom Workflows**:
   - Allow predefined workflows instead of LLM-driven execution.

3. **Dashboard**:
   - Add a monitoring interface to track workflow progress.
