# PDF OCR and Translation Agent

The complete agent code is located in the `doc-processing.ipynb` notebook. 

This project utilizes an OCR model (such as `glm-ocr`) for text extraction, and a separate language model for the translation task (e.g., `gemma4:e2b`). For the provided code to work, these models must be accessible through the Ollama API.

---

## How to Run

1. Open the `doc-processing.ipynb` file using a Jupyter Notebook environment (such as VS Code with the Jupyter extension).
2. Select your installed Python kernel.
3. Install the required dependencies.
4. Run the notebook cells sequentially.

---

## OCR Performance

| Model | Hardware | Seconds Per Page* |
| :--- | :--- | :--- |
| `glm-ocr` | Apple Silicon M4 | 20 |

> `*` *Performance metrics are based on a PDF page densely packed with text. Execution time will vary depending on the actual amount of text per page.*

---

## Translation Performance

| Model | Hardware | Seconds Per Page* |
| :--- | :--- | :--- |
| `gemma4:e2b` | Apple Silicon M4 | 30 |
| `gemma4:e4b` | Apple Silicon M4 | 90 |

> `*` *Performance metrics are based on a PDF page densely packed with text. Execution time will vary depending on the actual amount of text per page.*

## Future Work
Planned features and upcoming enhancements for this project include:

* **Advanced Document Formatting:** Upgrading the agent to automatically convert raw Markdown text into structured visual schemes, mind maps, or flowcharts.
* **Intelligent Summarization:** Implementing a feature that generates concise executive summaries or bulleted key takeaways from the translated/OCR'd documents.
* **Multi-Format Support:** Expanding the agent's capabilities to export final outputs into multiple formats, such as HTML, or polished PDFs.
* **Command Line Interface (CLI):** Develop a standalone CLI application to let users run OCR and translation tasks directly from the terminal without needing to open Jupyter Notebook.
* **Production-Ready Frameworks:** Re-architect the agent using a structured orchestration library like **LangChain** to improve prompt management, error handling, and component scalability.