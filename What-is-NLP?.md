### What is NLP?

NLP, Natural Language Processing, is a field of computer science, artificial intelligence, and computational linguistics, concerned with the interactions between computers and human (natural) languages. This field enables computers to derive meaning from human or natural language inputs, allowing to automate works that some person should supervise.

In our project, we use Natural Language Processing to extract different entities within a document. For this task, we use some libraries elaborated by the Natural Language Processing Group at Stanford Universit, called Stanford NER.

### What is NER?

NER or Named-entity recognition is a subtask of information extraction that seeks to locate and classify named entities in text into predefined categories, such as the names of persons, organizations, locations, expressions of times, quantities, monetary values, percentages, etc.

Most research on NER systems has been structured as taking an unannotated block of text, such as this one:

_Jim bought 300 shares of Acme Corp. in 2006._

And producing an annotated block of text that highlights the names of entities:

_Jim **[Person]** bought 300 shares of Acme Corp. **[Organization]** in 2006 **[Time]**._

Stanford NER is also known as CRFClassifier. The software provides a general implementation of (arbitrary order) linear chain Conditional Random Field (CRF) sequence models. That is, by training your own models on labeled data, you can actually use this code to build sequence models for NER or any other task.
