# K-MathTTS

## Installation

1. Create a Conda environment and install packages:
   ```sh
   conda create -n kmath python=3.12
   conda activate kmath
   pip install -r requirements.txt
   ```

2. Install Tesseract:
   - **Windows**: Install from the [official UB Mannheim builds](https://github.com/UB-Mannheim/tesseract/wiki) and add it to your **PATH**.
   - **Linux**:
     ```sh
     sudo apt-get install tesseract-ocr
     ```

## How to Use

1. Basic CLI:
   ```sh
   python Inference.py -i /source_directory -o /output_directory -d /database_directory_for_rag --debug --full
   ```

2. Additional options:
   - **Use RAG**: add `--rag` (note: RAG is somewhat unstable at the moment).
   - **Inspect steps**: add `--debug` (generates CSV logs at `logs/steps.csv`).
   - **Generate speech**: add `--full` (creates MP3 files).

3. Run the web demo:
   ```sh
   python web_launcher.py
   ```
   - The web demo does **not** use RAG and does **not** generate speech.
   - To enable RAG, change line 16 from `False` to `True` and set the DB path if you’re not using the default.
   - Built with Gradio. *(To create a public link, launch with `share=True`.)*

4. Code comments
   - Each function includes clear comments to help you identify its purpose quickly.

## Other Information

- Per-step outputs are saved as CSV files under `logs/`.
- **OCR**: Takes an image and produces a JSON-structured file.
- **Parser**: Splits fractions and inequality symbols.
- **Translator**: Converts content to LaTeX.
- **Merger**: Merges LaTeX outputs.


