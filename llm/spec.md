# **Thicket: Developer Specification**

## **1. Overview**

**Thicket** is a single-page web application for exploring, branching, and comparing LLM-powered conversations. It allows users to:

* Start at a root prompt and branch off new prompts at any point.
* Query multiple LLMs per prompt, viewing responses side by side.
* Merge branches, linearize conversations, and annotate nodes.
* Attach files and text to nodes, with all data handled client-side.
* Seamlessly navigate and visualize the conversation tree in both creative (tree) and focused (linear) views.

The app is **fully client-side** (static deployment, e.g. Vercel/Netlify/GitHub Pages), calling LLM APIs directly using user-provided keys.

---

## **2. Functional Requirements**

### **2.1 Core User Stories**

* **Start a Conversation:** User enters a root prompt, selects which LLM(s) to query, and receives side-by-side responses.
* **Branching:** User can continue the conversation by branching from any previous node (prompt/response), creating a new child node.
* **Merging:** User can select two or more nodes and merge their contexts for a new prompt.
* **Linearize:** User can focus on one path ("thread mode") for a classic chat-like experience, with easy navigation back to the tree.
* **Attachment Support:** User can attach files or text to any node; attachments persist through child branches.
* **LLM Configuration:** User can add/manage multiple LLM API keys and select which LLMs to use per prompt.
* **Export/Import:** User can export/import the entire conversation tree (including attachments and LLM configs) as a portable JSON file.
* **Session Persistence:** All data persists in browser storage (IndexedDB for attachments, localStorage for metadata).
* **Dark Mode:** Full support for dark/light themes, auto-detected via system preference.

### **2.2 Non-Functional**

* **No Backend:** No server-side code; app is 100% client-rendered.
* **Privacy:** All user data stays in browser storage unless exported or explicitly sent to LLM APIs.
* **Extensible:** Codebase should allow easy addition of new LLM providers.

---

## **3. Architecture**

### **3.1 Frontend Stack**

* **Framework:** React + Vite (preferred for speed; Next.js in static export mode is acceptable).
* **Tree Visualization:** [react-flow](https://reactflow.dev/) for graph editing and display.
* **State Management:** `zustand` or `redux` (simple, persistent state).
* **UI Library:** shadcn/ui or daisyUI with Tailwind CSS for modern, easily themed components.
* **Storage:**

  * **Metadata:** localStorage.
  * **Large Files:** IndexedDB (via [idb-keyval](https://www.npmjs.com/package/idb-keyval) or similar).
* **API Calls:** Direct to LLM providers with API keys managed client-side.

### **3.2 App Structure**

* **Left Sidebar:** LLM API key management, session import/export, settings.
* **Main Canvas:** Pan/zoomable tree of prompts/responses (react-flow), with visual indicators for branches, merges, and current focus.
* **Right Panel / Modal:** Node details, attachments, response comparison, branch/merge/continue actions.
* **Top Bar:** Theme toggle, breadcrumbs, search/jump.

### **3.3 Data Model**

```ts
type Attachment = {
  id: string;
  type: 'file' | 'text';
  name: string;
  data?: ArrayBuffer | string;
  mimeType?: string;
};

type LLMProvider = 'openai' | 'anthropic' | 'cohere' | string;

type LLMResponse = {
  id: string;
  provider: LLMProvider;
  model: string;
  responseText: string;
  timestamp: number;
  attachments?: Attachment[];
  error?: string;
};

type ConversationNode = {
  id: string;
  parentIds: string[]; // for merges
  prompt: string;
  attachments?: Attachment[];
  llmResponses: LLMResponse[];
  children: string[]; // array of ConversationNode ids
  timestamp: number;
  annotations?: string;
};

type ThicketState = {
  nodes: Record<string, ConversationNode>;
  rootId: string;
  currentFocusId: string;
  llmConfigs: Record<LLMProvider, { apiKey: string; models: string[] }>;
  ui: { theme: 'dark' | 'light'; viewMode: 'tree' | 'linear'; };
  version: string;
};
```

* All user data is held in this state and persisted on each change.

---

## **4. API & Data Handling**

### **4.1 LLM API Abstraction**

* Create a provider interface for querying LLMs:

  ```ts
  interface LLMProviderAdapter {
    name: string;
    models: string[];
    query(prompt: string, options: { model: string, attachments?: Attachment[] }): Promise<string>;
  }
  ```
* Implement adapters for OpenAI, Anthropic, etc.
* Prompt context is derived by walking up the tree from the current node.

### **4.2 Attachments**

* Support for file/text upload at any prompt.
* Files are not uploaded to any server—if LLM supports file context, use the file via API; otherwise, summarize file and include text.
* Large files stored in IndexedDB, referenced by node/response IDs.

### **4.3 Session Export/Import**

* All data (including binary file data) is exportable as a single JSON file (encode binary data as base64 or reference with file blobs).

### **4.4 Error Handling**

* API errors per LLM response are caught and displayed inline, never block the UI.
* Session import errors are handled gracefully with error messages and partial recovery if possible.
* File size limits for attachments, with clear error messages.
* If browser storage quota is exceeded, warn user and prevent further saves.

---

## **5. UI/UX Details**

### **5.1 Tree Exploration**

* Pan/zoomable canvas for branching visualization.
* Nodes are colored/highlighted by state (active path, merge, attachment, error, etc).
* Click node to focus; double-click to open detail panel.
* Minimap and breadcrumbs for large trees.

### **5.2 Linearized Chat**

* Single “thread” from root to current node shown as classic chat, with option to branch at any turn.
* Breadcrumbs at top to jump to any ancestor or switch to tree view.

### **5.3 Comparing LLMs**

* Prompt node displays responses from all selected LLMs side by side.
* “Continue from here” under each response to start a new branch.

### **5.4 Merging**

* Multi-select nodes in tree (via Ctrl/Cmd+click or selection box).
* “Merge & Continue” action combines context of selected nodes for new prompt.

### **5.5 Attachments**

* Attach files/text by dragging onto a node or via upload button.
* List all relevant attachments in sidebar when focused on a node.

### **5.6 Settings/Config**

* Add/manage API keys (never stored outside browser).
* Select preferred models per provider.
* Theme toggle (dark/light/auto).

---

## **6. Error Handling & Recovery**

* **LLM API Errors:** Per-response, show error message (e.g., invalid key, rate limit, network error).
* **Attachment Failures:** Validate file size/type before saving, alert on failure, never lose parent node data.
* **Tree Corruption:** Detect cycles, orphaned nodes, or corrupted state; offer restore-from-backup if detected.
* **Storage Quota:** Monitor storage usage, warn on approaching limits, allow “archive”/export.
* **Session Import:** Validate structure, show errors for invalid files, partial import if possible.

---

## **7. Testing Plan**

### **7.1 Unit Testing**

* Test all state management actions (add node, branch, merge, add attachment, etc).
* Test LLM provider adapters with mock APIs.
* Test serialization/deserialization for export/import.

### **7.2 Integration Testing**

* Simulate user flows: new conversation, branching, merging, attachments, LLM config, import/export.
* Mock LLM API failures to test UI error handling.

### **7.3 UI Testing**

* Ensure tree navigation is smooth, nodes are accessible and interactable.
* Test dark/light theme toggling.
* Test drag & drop/file uploads for all major browsers.
* Check responsive layout (desktop, tablet, mobile).

### **7.4 Manual Testing**

* Large conversations (100+ nodes, many attachments): test performance and usability.
* Export/import with attachments: test full round-trip.
* API key management: test add/remove, invalid keys, provider switching.

### **7.5 Accessibility Testing**

* Keyboard navigation for all major actions.
* ARIA roles for tree, chat, and modals.
* Color contrast for all visual elements.

---

## **8. Deliverables & Milestones**

* [ ] Set up project, scaffolding, and core state.
* [ ] Implement core UI: tree view (react-flow), linear view, sidebar, top bar.
* [ ] Integrate LLM API adapters, response handling, error UI.
* [ ] File/text attachment support, storage, and attachment UI.
* [ ] Merge/branch logic, path linearization, breadcrumbs, minimap.
* [ ] Export/import logic, session management, dark mode.
* [ ] Testing, polish, and deployment.

---

## **9. Security Notes**

* All API keys are stored only in browser localStorage, never sent to a backend.
* File attachments never leave the browser unless explicitly sent as part of an LLM prompt.
* Session data is encrypted for export (optional; user toggle).

---

## **10. Documentation**

* `README.md` with setup, local dev instructions, static build, deployment.
* Inline code comments and architecture overview.
* End-user docs for main flows: branching, merging, attachments, export/import, API config.

---

## **11. Stretch Goals (V2+)**

* **Realtime Collaboration:** Multi-user editing via CRDTs and peer-to-peer protocols (if a backend is added).
* **Cloud Storage Integration:** Optional save/load to user’s cloud drive (Google Drive/Dropbox).
* **Voice/Audio Attachments:** Allow recording and playback in nodes.
* **More LLMs:** Plug-in system for adding new providers easily.
* **Search/Tagging:** Node search and tagging for large trees.
* **Custom Prompts/Presets:** Save and reuse prompt templates.

---
