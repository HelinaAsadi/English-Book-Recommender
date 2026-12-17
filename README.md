# English Book Semantic Recommender
**An interactive book recommender that makes book suggestions based on users query(an explanation about the kind of book they want to read), and allows filtering to receive recommendations with specific book categories and vibes.**  
<br />
<br />
The projects includes 5 main components:
1. Preprocessing data; checking for missing values and redundant attributes, feature creation(tagged-descriptions)
2. Creating 384 dimensional sentence embeddings for book descriptions and saving them in a chroma vector database. Using similarity search (Nearest Neighbors with k=50 and cosine similarity) to find book recommendations in the vector database that match user query.
3. Applying zero-shot classification to remap book categories more appropraitely.
4. Using text xlassification to do sentiment analysis and label each book with its corresponding tone/vibe.
5. Integrating semantic similarity, category classification, and sentiment signals into an interactive Gradio interface for book exploration.

<img width="940" height="566" alt="image" src="https://github.com/user-attachments/assets/3cd209c6-9a9b-4b3b-b3e8-8035f49ce075" />


<img width="940" height="536" alt="image" src="https://github.com/user-attachments/assets/6d93b985-7720-42b3-aebf-77c4631456b9" />


Data: [7k books with metadata from kaggle](https://www.kaggle.com/datasets/dylanjcastillo/7k-books-with-metadata/data)  

Models:
* [Sentence Transformers Model](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)
* [Model for Sentiment Analysis](https://huggingface.co/j-hartmann/emotion-english-distilroberta-base)
  
Credit: [FreeCodeCamp's Youtube Tutorial](https://youtu.be/Q7mS1VHm3Yw?si=5TQ31s73IO02v6-U)

**See full documentation in Persian [here](https://drive.google.com/file/d/1StfVkdyf_PkqDVS1jfL2jG94xLstAOOv/view?usp=drive_link).**

