## DESCRIPTION

This lab is about how to build a smart chatbot that can answer questions using specific documents as its knowledge source

Here is what covered in notebook workspace:

*   Developed a conversational AI chatbot using the OpenAI API and the LangChain framework to manage the dialogue flow.
*   Identified and analyzed the limitation of large language models providing incorrect or outdated information, known as hallucinations.
*   Built a specialized knowledge base by processing a dataset of AI research papers and storing them in a Pinecone vector database for efficient searching.
*   Implemented a Retrieval-Augmented Generation (RAG) pipeline to fetch relevant information from the database for each user query.
*   Designed a system that automatically enhances user questions with specific context from the knowledge base before sending them to the AI.
*   Successfully created a final chatbot capable of answering complex, specialized questions accurately by leveraging external, up-to-date information.