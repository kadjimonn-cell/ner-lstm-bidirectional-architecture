# One Direction or Two? Designing and Inspecting LSTM Architectures for Token-Level Named Entity Recognition

Research Paper No. 01 by Adjimon Kouatonou, MBA, Mercy University, December 2026.
ORCID: https://orcid.org/0009-0005-5500-4919

This repository holds the notebook behind the paper. Two named entity recognition architectures are designed and inspected before any training takes place. Model A, a unidirectional LSTM, carries 673,479 parameters. Model B changes exactly one setting, a bidirectional LSTM, and carries 706,951 parameters. The second direction costs exactly 33,472 parameters (+4.97%), each one traced to its layer. The shared embedding table alone holds 640,000 parameters, 95.0% of Model A and 90.5% of Model B. Both models are verified by forward pass to return (4, 40, 7) outputs, seven BIO tag scores at every token position. Neither model was trained, so no accuracy claim is made about which one tags better.

## Links

- Paper, DOI 10.5281/zenodo.25428359: https://doi.org/10.5281/zenodo.25428359
- Notebook on Google Colab: https://colab.research.google.com/drive/14NZSPRuYUgNc1VxegukK_G0O4Wlh8HJQ?usp=sharing
- LinkedIn article: https://www.linkedin.com/pulse/one-direction-two-designing-inspecting-lstm-named-adjimon-kouatonou--nybvc/
- Newsletter: https://www.linkedin.com/pulse/one-direction-two-designing-lstm-architectures-named-kouatonou--fw3wc/
- Medium: https://medium.com/@adjimonkouatonou/one-direction-or-two-designing-and-inspecting-lstm-architectures-for-token-level-named-entity-4411a943987f
- ResearchGate: https://www.researchgate.net/publication/419070730_One_Direction_or_Two_Designing_and_Inspecting_LSTM_Architectures_for_Token-Level_Named_Entity_Recognition
- Author hub: https://kadjimonn-cell.github.io/

Keywords: named entity recognition, NER, BIO tagging, sequence labeling, LSTM, bidirectional LSTM, TensorFlow, Keras, deep learning, natural language processing.
