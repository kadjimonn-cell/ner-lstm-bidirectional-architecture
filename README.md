# One Direction or Two? LSTM Architectures for Token-Level Named Entity Recognition

Research notebook and paper by Adjimon Kouatonou, Mercy University, December 2026.

This repository holds the notebook behind the paper "One Direction or Two? Designing and Inspecting LSTM Architectures for Token-Level Named Entity Recognition." Two named entity recognition architectures are designed and inspected before any training takes place. Model A reads sequences in one direction with a standard LSTM and carries 673,479 trainable parameters. Model B changes exactly one setting, a bidirectional LSTM, and carries 706,951. The second direction costs exactly 33,472 parameters (+4.97%), each one traced to its layer, and the embedding table alone holds 640,000 parameters, 95.0% of the smaller model. Both models are verified by forward pass to return (4, 40, 7) outputs, seven BIO tag scores at every token position. Neither model is trained, and no accuracy is claimed.

## Links

- Paper (LinkedIn Article): https://www.linkedin.com/pulse/one-direction-two-designing-inspecting-lstm-named-adjimon-kouatonou--nybvc/
- Notebook on Google Colab: https://colab.research.google.com/drive/14NZSPRuYUgNc1VxegukK_G0O4Wlh8HJQ?usp=sharing
- Author hub: https://kadjimonn-cell.github.io/

Keywords: named entity recognition, NER, BIO tagging, sequence labeling, LSTM, bidirectional LSTM, TensorFlow, Keras, parameter analysis
🇺🇸 Permanent record (DOI): https://doi.org/10.5281/zenodo.25059201 🇺🇸
