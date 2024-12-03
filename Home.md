<html><head></head><body><h3><strong>Technical Design Document v0.004</strong></h3>
<hr>
<h4><strong>Project Name</strong>: OpenAI Agent Orchestrator</h4>
<h4><strong>Document Version</strong>: 1.3</h4>
<hr>
<h3><strong>1. Overview</strong></h3>
<p>The OpenAI Agent Orchestrator provides an interface for users to create, manage, and execute <strong>agents</strong> within the context of their organizations. An <strong>agent</strong> is a named collection of tools and a specific prompt that determines its behavior.</p>
<p>Agents can be private (restricted to an organization) or public (accessible across all organizations). Usage of agents is facilitated through APIs, enabling seamless integration with other applications.</p>
<hr>
<h3><strong>2. Goals and Non-Goals</strong></h3>
<h4><strong>Goals</strong>:</h4>
<ol>
<li>Allow users to belong to organizations and manage agents within their organizational context.</li>
<li>Enable agents to be public or private, based on user preference.</li>
<li>Support usage of agents through API calls with appropriate access controls.</li>
<li>Track and log agent usage for analytics and monitoring.</li>
<li>Maintain a modular design with database abstraction to support future flexibility.</li>
</ol>
<h4><strong>Non-Goals</strong>:</h4>
<ol>
<li>Real-time collaboration on agent creation.</li>
<li>Providing advanced analytics or dashboards (can be added in future iterations).</li>
</ol>
<hr>
<h3><strong>3. Functional Requirements</strong></h3>
<ol>
<li>
<p><strong>User Management</strong>:</p>
<ul>
<li>Each user belongs to an organization.</li>
<li>Authentication and authorization ensure users can only manage their organization's agents.</li>
</ul>
</li>
<li>
<p><strong>Agent Management</strong>:</p>
<ul>
<li>Users can create, update, and delete agents within their organization.</li>
<li>Agents can be marked as public (accessible to all organizations) or private (restricted to the creator's organization).</li>
<li>Agent details include name, tools, prompt, and visibility status.</li>
</ul>
</li>
<li>
<p><strong>Agent Execution via API</strong>:</p>
<ul>
<li>Expose APIs for executing agents.</li>
<li>Validate API access based on agent visibility and user authorization.</li>
</ul>
</li>
<li>
<p><strong>Usage Tracking</strong>:</p>
<ul>
<li>Log agent usage, including the user, organization, inputs, outputs, and execution timestamps.</li>
</ul>
</li>
<li>
<p><strong>Database Abstraction</strong>:</p>
<ul>
<li>Abstract database operations for agent management and usage logging.</li>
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
<li><strong>Frontend (Wizard)</strong>: Interface for creating and managing agents.</li>
<li><strong>Backend</strong>: API for managing agents, executing them, and logging usage.</li>
<li><strong>Database</strong>: Stores user, organization, agent, and usage data.</li>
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
<li>Ensure agents are only accessible based on their visibility and the user's organizational context.</li>
</ul>
</li>
</ol>
<hr>
<h4><strong>4.2. Component Diagram</strong></h4>
<pre><code class="language-plaintext">+-------------------+
|      Frontend     |
| - Agent Wizard    |
+-------------------+
          |
          v
+-------------------+
|      Backend      |
| - Agent APIs      |
| - Auth Middleware |
| - Tool Execution  |
+-------------------+
          |
          v
+-------------------+         +-------------------+
| Database Manager  | &lt;-----&gt; | MySQL (default)   |
| - StorageManager  |         | - Users           |
| - Abstract Layer  |         | - Organizations   |
+-------------------+         | - AgentConfig     |
                              | - AgentUsage      |
                              +-------------------+
</code></pre>
<hr>
<h3><strong>5. Implementation Details</strong></h3>
<h4><strong>5.1. Core Modules</strong></h4>
<ol>
<li>
<p><strong>Frontend</strong>:</p>
<ul>
<li>React-based wizard-style interface for creating and managing agents.</li>
<li>Allows users to:
<ul>
<li>Name the agent.</li>
<li>Select tools.</li>
<li>Define prompts.</li>
<li>Choose visibility (public or private).</li>
</ul>
</li>
</ul>
</li>
<li>
<p><strong>Backend</strong>:</p>
<ul>
<li>Developed using <strong>FastAPI</strong> for high performance and scalability.</li>
<li>Includes:
<ol>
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
<li><strong>Usage Tracking</strong>:
<ul>
<li>Log each API call to execute an agent.</li>
</ul>
</li>
<li><strong>Authentication and Authorization</strong>:
<ul>
<li>Middleware to enforce user access and visibility rules.</li>
</ul>
</li>
</ol>
</li>
</ul>
</li>
<li>
<p><strong>Storage Manager</strong>:</p>
<ul>
<li>Abstract class defining CRUD operations for agents, users, and organizations.</li>
<li>Implements database-agnostic storage methods.</li>
<li>Default implementation: <code inline="">MySQLStorageManager</code>.</li>
</ul>
</li>
<li>
<p><strong>Tools Module</strong>:</p>
<ul>
<li>Implements tools (e.g., <code inline="">Search</code>, <code inline="">Data</code>, <code inline="">HTMLTable</code>, <code inline="">HTMLToPDF</code>, <code inline="">Email</code>).</li>
<li>Dynamically registered and accessible to agents.</li>
</ul>
</li>
</ol>
<hr>
<h4><strong>5.2. Database Schema</strong></h4>
<ol>
<li><strong>User Table (<code inline="">Users</code>)</strong>:
<ul>
<li>Stores user information.</li>
</ul>
</li>
</ol>

Field | Type | Description
-- | -- | --
id | INT (PK) | Unique identifier for the user.
name | VARCHAR(255) | Name of the user.
email | VARCHAR(255) | Email of the user.
org_id | INT (FK) | Organization the user belongs to.
created_at | DATETIME | Timestamp of user creation.


<hr>
<h3><strong>6. Access Control</strong></h3>
<ol>
<li>
<p><strong>Private Agents</strong>:</p>
<ul>
<li>Only users from the same organization can view or execute private agents.</li>
</ul>
</li>
<li>
<p><strong>Public Agents</strong>:</p>
<ul>
<li>Accessible to all users, regardless of their organization.</li>
</ul>
</li>
<li>
<p><strong>API Tokens</strong>:</p>
<ul>
<li>Use API tokens to authenticate requests.</li>
<li>Tokens are tied to specific users for tracking.</li>
</ul>
</li>
</ol>
<hr>
<h3><strong>7. Error Handling</strong></h3>
<ol>
<li>
<p><strong>Frontend</strong>:</p>
<ul>
<li>Validate agent details (e.g., name, prompt, visibility).</li>
<li>Display error messages for failed API calls.</li>
</ul>
</li>
<li>
<p><strong>Backend</strong>:</p>
<ul>
<li>Validate agent configurations before saving.</li>
<li>Enforce access controls for private agents.</li>
</ul>
</li>
<li>
<p><strong>Database</strong>:</p>
<ul>
<li>Ensure data consistency through constraints (e.g., foreign keys).</li>
</ul>
</li>
</ol>
<hr>
<h3><strong>8. Testing</strong></h3>
<ol>
<li>
<p><strong>Unit Tests</strong>:</p>
<ul>
<li>Test individual components (e.g., tool execution, agent creation).</li>
</ul>
</li>
<li>
<p><strong>Integration Tests</strong>:</p>
<ul>
<li>Test end-to-end workflows, including API calls and database interactions.</li>
</ul>
</li>
<li>
<p><strong>Load Testing</strong>:</p>
<ul>
<li>Simulate multiple users accessing public and private agents.</li>
</ul>
</li>
</ol>
<hr>
<h3><strong>9. Future Enhancements</strong></h3>
<ol>
<li>
<p><strong>Advanced Analytics</strong>:</p>
<ul>
<li>Provide dashboards for tracking agent usage metrics.</li>
</ul>
</li>
<li>
<p><strong>Role-Based Access Control (RBAC)</strong>:</p>
<ul>
<li>Add support for user roles (e.g., admin, editor, viewer).</li>
</ul>
</li>
<li>
<p><strong>Cloud Integration</strong>:</p>
<ul>
<li>Support for cloud databases like AWS RDS or GCP Firestore.</li>
</ul>
</li>
<li>
<p><strong>Agent Sharing</strong>:</p>
<ul>
<li>Allow sharing private agents across multiple organizations.</li>
</ul>
</li>
</ol>
<hr>
<p>This document now includes support for organizations, agent visibility, and usage via APIs. Let me know if further refinements are needed! 😊</p></body></html>