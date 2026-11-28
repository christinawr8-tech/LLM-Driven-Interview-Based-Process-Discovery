This repository contains all supplementary materials associated with the paper “AI-Driven Interview-Based Process Discovery: A Conversational Agent for Eliciting Process Knowledge and Generating Process Models.” 
The repository provides the full artifact implementation and supporting research materials to ensure transparency, reproducibility, and extensibility of the presented work. Specifically, it includes (1) the source code of the developed prototype, including agent configurations and transformation logic, (2) evaluation data sets, ground-truth process models, generated process models, and computed evaluation results, and (3) the complete data basis for the systematic literature review, including screening results. The materials allow researchers and practitioners to reproduce the evaluation, analyse the artifact design, and build upon the proposed LLM-driven interview-based process discovery framework.

## Setup
### 1. Install Langflow and choose one option

**Option A: Langflow Desktop (Windows, macOS).** Download and install it from <https://www.langflow.org/desktop>. No Python setup is needed.

**Option B: Python package (Windows, macOS, Linux).** Requires Python 3.10 to 3.13 and [uv](https://docs.astral.sh/uv/).

```bash
uv venv
uv pip install langflow==1.13.2
uv run langflow run
```
Langflow opens at <http://127.0.0.1:7860>.

**Option C: Docker.**

```bash
docker run -p 7860:7860 langflowai/langflow:1.13.2
```

Langflow opens at <http://localhost:7860>. With this option, generated files are stored inside the container.

### 2. Start the layout server
The layout server adds the positions of all elements to the BPMN XML so that the model can be displayed as a diagram.
Download the folder `bpmn_layout_server` and open a terminal inside this folder. Start the server with Node.js or with Docker.

**With Node.js:**
```bash
npm install
node server.js
```

**With Docker:**
```bash
docker compose up bpmn_layout_server
```

In both cases the terminal shows `Server running at http://localhost:3001`. Keep the terminal open while you use the prototype.
To check that the server is reachable, open <http://localhost:3001> in a browser. The message `Cannot GET /` means that the server is running.

### 3. Import and configure the flow

1. Download `Interview_Process_Discovery.json` from this repository.
2. In Langflow, create a new flow and choose **Import**, or drag the file onto the Langflow start page.
3. Click the **Language Model** field of the **Interview Agent**, set up the **OpenAI** provider with your API key and select **gpt-5.1**.
4. Select the same model in the **Transformer Agent**.
5. Click the **BPMN XML Generator** and enter the address of the layout server in the field **Layout Server URL (optional)** in the component settings:

   ```
   http://localhost:3001/process-bpmn
   ```
   If Langflow itself runs in Docker, use `http://host.docker.internal:3001/process-bpmn` instead.
6. Save the flow.

## Usage

1. Make sure the layout server is running, then click **Playground** in Langflow.
2. Write a first message, for example `Hello`. The Interview Agent introduces itself and starts the interview.
3. Answer the questions. The agent asks one question per turn and follows up on gaps and alternative paths.
4. When all information is collected, the agent presents a summary. Request changes or confirm it explicitly.
5. After your confirmation, a card **Waiting for Human Input** appears:
   - **Approve** starts the model generation.
   - **Reject** continues the interview; tell the agent what should be changed or added.
6. The result appears in the chat: a summary line, the validated JSON representation and the BPMN XML. The summary line ends with `layout: bpmn-auto-layout server` when the layout server was used.

Start a **new session** in the Playground for every new interview, because the agent uses the messages of the current session as its memory.

## Output

- The BPMN XML is always shown in the chat and can be copied into a file with the extension `.bpmn`.
- In addition, the generator saves `process_model_<timestamp>.bpmn` and the JSON representation to `~/langflow_bpmn_output`, i.e. a folder in the home directory of the user running Langflow (for example `C:\Users\<name>\langflow_bpmn_output`). The folder is created automatically.
- If the folder cannot be written, the model is still shown in the chat together with a note.
- With Docker or a server installation of Langflow, the files are saved inside the container or on the server. Mount a volume or copy the XML from the chat.
- Open the `.bpmn` file in <https://demo.bpmn.io> or Camunda Modeler.

## Running without the layout server

If Node.js and Docker are not available, the prototype can be used without the layout server. Skip step 2 of the setup and leave the field **Layout Server URL (optional)** empty. The generator then computes the diagram positions with a built-in Python layout, and the summary line of the result ends with `layout: built-in Python layout`.
The generator also switches to the built-in layout automatically when a layout server is configured but cannot be reached.

The layout only affects how the diagram is drawn. Elements, sequence flows and conditions of the model are identical in both cases. The built-in layout is intended for sequential processes with simple branches and loops, for nested or parallel gateway structures, the layout server produces clearer diagrams.
