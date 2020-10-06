+ Data collection
Collected several articles in the field computer and information science from cyberleninka (2000 articles in total)
Removed too short paragraphs, special symbol, literature reference, separate the keyword list from the text
+ Data preprocessing
The article's paragraphs and keywords are passed through a processor for tokenization, lemmarization, part of speech analization; passed through a multi language pretrained sentence embedder. In the progress, non-keyword noun phrases are also extracted and processed together with keywords and marked negative output (keywords are positive marked). Finally it is split into training set and test set (75-25). The training set is rebalanced (due to the number of non-keyword noun phrases vastly outnumbered the number of keywords, this will be classified an imbalanced classification problem, undersample or in this case, oversample is needed)
Input included 29 features: phrase's length (in words) (PL), number of occurrences (TF), position of first appearance in the text (FA), number of occurences in corpus (DF), 25-point interpolation of cosine similarity scores between phrase and paragraphs (CS)
+ Network training
Built a network with pytorch output a single number as confident score (answer the question: is this a good keyword?). Trained and evaluated with the dataset collected. 