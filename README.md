Bug 1: Empty Vocabulary (Crash Issue)
The program crashes because no words are being added to the vocabulary.
Cause: Token filter only allows numeric values.
Fix: Change the condition from tok.isdigit() to tok.isalpha() so words are included.

Bug 2: Model Not Learning
Training runs but loss does not decrease and accuracy stays very low.
Causes:
Incorrect derivative used during backpropagation.
Input vectors are all zeros.
Fixes:
Correct the derivative formula to (1.0 - self._hs[t + 1] ** 2)
Change vector assignment from vec[idx] = 0.0 to vec[idx] = 1.0

Bug 3: Wrong Predictions After Training
Model trains but always returns "I don't understand".
Cause: Confidence threshold is too high.
Fix: Reduce CONFIDENCE_THRESHOLD from 0.95 to 0.75.

Bug 4: Slow or Poor Convergence
Model does not learn effectively even after fixing other bugs.
Cause: Learning rate is too low.
Fix: Increase LEARNING_RATE from 0.005 to 0.02.
