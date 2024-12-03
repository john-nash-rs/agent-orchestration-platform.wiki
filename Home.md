<html><head></head><body><h3><strong>Technical Design Document v0.005</strong></h3>
<hr>
<h4><strong>Project Name</strong>: OpenAI Agent Orchestrator</h4>
<h4><strong>Document Version</strong>: 1.4</h4>
<hr>
<h3><strong>1. Overview</strong></h3>
<p>The OpenAI Agent Orchestrator enables users to create, manage, and execute <strong>agents</strong> within an organizational context. An <strong>agent</strong> is a named collection of tools and a specific prompt defining its behavior. Tools and agents can be marked as <strong>public</strong> or <strong>private</strong> to an organization.</p>
<p>Users can upload Python files to define custom tools dynamically. These tools are automatically registered using annotations and can be marked as public (accessible to all organizations) or private (restricted to the user's organization). Agents execute tasks via APIs, with usage metrics logged in a database.</p>
<p>This modular and extensible design allows seamless integration of organizational workflows with OpenAI's LLM capabilities.</p>
<hr>
<h3><strong>2. Goals and Non-Goals</strong></h3>
<h4><strong>Goals</strong>:</h4>
<ol>
<li>Enable users to upload custom Python files to add tools dynamically.</li>
<li>Allow tools and agents to be marked as <strong>public</strong> or <strong>private</strong> for organizational access control.</li>
<li>Support usage of agents through APIs with appropriate access and visibility restrictions.</li>
<li>Provide modular storage for managing users, organizations, tools, agents, and usage logs.</li>
<li>Log and monitor agent and tool usage for analytics.</li>
</ol>
<h4><strong>Non-Goals</strong>:</h4>
<ol>
<li>Real-time collaboration during agent or tool creation.</li>
<li>Tool code validation beyond syntax checks (tool behavior is the uploader's responsibility).</li>
</ol>
<hr>
<h3><strong>3. Functional Requirements</strong></h3>
<ol>
<li>
<p><strong>Tool Management</strong>:</p>
<ul>
<li>Users can upload Python files containing tools.</li>
<li>Tools are automatically registered using annotations.</li>
<li>Tools can be marked as public (accessible to all organizations) or private (restricted to the uploader's organization).</li>
</ul>
</li>
<li>
<p><strong>Agent Management</strong>:</p>
<ul>
<li>Users can create, update, and delete agents within their organization.</li>
<li>Agents can include any tools (public or private) available to the organization.</li>
<li>Agents can be marked as public (accessible across organizations) or private.</li>
</ul>
</li>
<li>
<p><strong>Agent Execution via API</strong>:</p>
<ul>
<li>Expose APIs for executing agents, validating visibility and organizational access.</li>
</ul>
</li>
<li>
<p><strong>Usage Tracking</strong>:</p>
<ul>
<li>Log agent and tool usage, including user, organization, input, output, and timestamps.</li>
</ul>
</li>
<li>
<p><strong>Database Abstraction</strong>:</p>
<ul>
<li>Abstract database interactions to support MySQL initially, with flexibility for other storage solutions.</li>
</ul>
</li>
</ol>
<hr>
<h3><strong>4. Technical Architecture</strong></h3>
<h4><strong>4.1. High-Level Architecture</strong></h4>
<ol>
<li>
<p><strong>Core Components</strong>:</p>
<ul>
<li><strong>Frontend (Wizard)</strong>: React-based UI for uploading tools, creating agents, and managing visibility.</li>
<li><strong>Backend</strong>: FastAPI service for managing tools, agents, and execution workflows.</li>
<li><strong>Database</strong>: Stores user, organization, tool, agent, and usage data.</li>
</ul>
</li>
<li>
<p><strong>Data Flow</strong>:</p>
<ul>
<li>User Input → UI → Backend → Database → Execution Results → Usage Logs</li>
</ul>
</li>
<li>
<p><strong>Access Control</strong>:</p>
<ul>
<li>Enforce visibility rules for tools and agents (public/private).</li>
</ul>
</li>
</ol>
<hr>
<h4><strong>4.2. Component Diagram</strong></h4>
<pre><code class="language-plaintext">+-------------------+
|      Frontend     |
| - Tool Upload     |
| - Agent Wizard    |
+-------------------+
          |
          v
+-------------------+
|      Backend      |
| - Agent APIs      |
| - Tool APIs       |
| - Auth Middleware |
+-------------------+
          |
          v
+-------------------+         +-------------------+
| Database Manager  | &lt;-----&gt; | MySQL (default)   |
| - StorageManager  |         | - Users           |
| - Abstract Layer  |         | - Organizations   |
+-------------------+         | - Tools           |
                              | - Agents          |
                              | - Usage Logs      |
                              +-------------------+
</code></pre>
<hr>
<h3><strong>5. Implementation Details</strong></h3>
<h4><strong>5.1. Core Modules</strong></h4>
<ol>
<li>
<p><strong>Frontend</strong>:</p>
<ul>
<li>React-based UI enabling:
<ul>
<li>Tool upload with visibility selection (public/private).</li>
<li>Agent creation wizard.</li>
<li>Visibility management for agents and tools.</li>
</ul>
</li>
</ul>
</li>
<li>
<p><strong>Backend</strong>:</p>
<ul>
<li>FastAPI service with APIs for:
<ol>
<li><strong>Tool Management</strong>:
<ul>
<li><code inline="">POST /tools</code>: Upload a new tool.</li>
<li><code inline="">GET /tools</code>: List tools available to the user (public and private for the organization).</li>
<li><code inline="">DELETE /tools/{id}</code>: Delete a tool.</li>
</ul>
</li>
<li><strong>Agent Management</strong>:
<ul>
<li><code inline="">POST /agents</code>: Create a new agent.</li>
<li><code inline="">GET /agents</code>: List agents visible to the user.</li>
<li><code inline="">GET /agents/{id}</code>: Retrieve details of an agent.</li>
<li><code inline="">DELETE /agents/{id}</code>: Delete an agent.</li>
<li><code inline="">PATCH /agents/{id}</code>: Update agent details.</li>
</ul>
</li>
<li><strong>Agent Execution</strong>:
<ul>
<li><code inline="">POST /agents/{id}/execute</code>: Execute an agent.</li>
</ul>
</li>
</ol>
</li>
</ul>
</li>
<li>
<p><strong>Storage Manager</strong>:</p>
<ul>
<li>Abstract class defining CRUD operations for users, organizations, tools, agents, and usage logs.</li>
<li>Default implementation: <code inline="">MySQLStorageManager</code>.</li>
</ul>
</li>
<li>
<p><strong>Tools Module</strong>:</p>
<ul>
<li>Supports dynamic tool registration using Python file upload.</li>
<li>Registers tools with visibility annotations (<code inline="">@register_tool</code>).</li>
</ul>
</li>
</ol>
<hr>
<h4><strong>5.2. Tool Registration Workflow</strong></h4>
<ol>
<li>
<p><strong>Tool Definition</strong>:</p>
<ul>
<li>Users upload a Python file containing tool classes annotated with <code inline="">@register_tool</code>.</li>
</ul>
</li>
<li>
<p><strong>Annotation for Registration</strong>:</p>
<pre><code class="language-python">@register_tool(name="CustomTool", visibility="private")
class CustomTool:
    def run(self, input_data):
        return f"Processed: {input_data}"
</code></pre>
</li>
<li>
<p><strong>Dynamic Loading</strong>:</p>
<ul>
<li>Backend dynamically loads tools from uploaded files using <code inline="">importlib</code>.</li>
<li>Registered tools are stored in the database with their visibility.</li>
</ul>
</li>
</ol>
<hr>
<h4><strong>5.3. Database Schema</strong></h4>
<ol>
<li><strong>Tools Table (<code inline="">Tools</code>)</strong>:
<ul>
<li>Stores tool details, including visibility.</li>
</ul>
</li>
</ol>

Field | Type | Description
-- | -- | --
id | INT (PK) | Unique identifier for the tool.
name | VARCHAR(255) | Name of the tool.
org_id | INT (FK) | Organization ID if private.
visibility | ENUM | public, private.
created_at | DATETIME | Timestamp of tool creation.


<hr>
<h3><strong>6. Access Control</strong></h3>
<ol>
<li>
<p><strong>Private Tools</strong>:</p>
<ul>
<li>Only users from the same organization can use or view private tools.</li>
</ul>
</li>
<li>
<p><strong>Public Tools</strong>:</p>
<ul>
<li>Accessible to all users, regardless of organization.</li>
</ul>
</li>
<li>
<p><strong>Private Agents</strong>:</p>
<ul>
<li>Restricted to users from the creator's organization.</li>
</ul>
</li>
<li>
<p><strong>Public Agents</strong>:</p>
<ul>
<li>Accessible across all organizations.</li>
</ul>
</li>
<li>
<p><strong>API Tokens</strong>:</p>
<ul>
<li>Authenticate requests with tokens tied to user accounts.</li>
</ul>
</li>
</ol>
<hr>
<h3><strong>7. Error Handling</strong></h3>
<ol>
<li>
<p><strong>Frontend</strong>:</p>
<ul>
<li>Validate file uploads for syntax and required annotations.</li>
<li>Show error messages for failed API calls.</li>
</ul>
</li>
<li>
<p><strong>Backend</strong>:</p>
<ul>
<li>Validate tool visibility and organizational access during execution.</li>
<li>Log errors for invalid tools or execution issues.</li>
</ul>
</li>
<li>
<p><strong>Database</strong>:</p>
<ul>
<li>Enforce visibility rules through constraints.</li>
</ul>
</li>
</ol>
<hr>
<h3><strong>8. Future Enhancements</strong></h3>
<ol>
<li>
<p><strong>Real-Time Metrics</strong>:</p>
<ul>
<li>Provide real-time usage metrics for tools and agents.</li>
</ul>
</li>
<li>
<p><strong>Advanced Search</strong>:</p>
<ul>
<li>Add search and filtering capabilities for tools and agents.</li>
</ul>
</li>
<li>
<p><strong>Role-Based Access Control (RBAC)</strong>:</p>
<ul>
<li>Introduce roles (e.g., admin, editor, viewer) for finer-grained permissions.</li>
</ul>
</li>
<li>
<p><strong>Cloud Integration</strong>:</p>
<ul>
<li>Add support for cloud-based storage backends.</li>
</ul>
</li>
</ol>
<hr>
</body></html>