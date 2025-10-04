# Pizza Restaurant AI Q&A

This is a simple Python project that allows users to ask questions about a fictional pizza restaurant. The application uses AI to answer questions based on a set of realistic, but fake, restaurant reviews.

## How it works

- The project loads a CSV file with sample pizza restaurant reviews.
- It uses vector embeddings to find the most relevant reviews for a user's question.
- An AI model (via Ollama and LangChain) generates an answer using the selected reviews as context.

## Usage

1. **Install dependencies:**
	```
	pip install -r requirements.txt
	```

2. **Run the application:**
	```
	python main.py
	```

3. **Ask your question:**  
	Type any question about the pizza restaurant (e.g., "Is the pizza good?", "How is the service?").  
	The AI will answer based on the reviews.

4. **Exit:**  
	Type `q` to quit the application.

## Files

- `main.py` – Main application loop for user interaction.
- `vector.py` – Loads reviews, creates vector database, and retrieves relevant reviews.
- `realistic_restaurant_reviews.csv` – Sample (fictional) reviews used as the knowledge base.
- `requirements.txt` – List of required Python packages.

## Requirements

- Python 3.8+
- Ollama and LangChain libraries (see `requirements.txt`)

## Ollama Models Required

You must have the following Ollama models installed locally:

- `llama3.2` (used for answering questions)
- `mxbai-embed-large` (used for generating embeddings)

To install these models, run:

```
ollama pull llama3:2
ollama pull mxbai-embed-large
```

Make sure Ollama is running and the models are available before starting the application.

## Notes

- All reviews are fictional and for demonstration purposes only.
- The AI runs locally and does not send your data to external servers.
