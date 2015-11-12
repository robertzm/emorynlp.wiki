### Result<br>
Accuracy on test data: 89.77%<br>
learning rate: 0.02, l1: 1.0E-6, bias: 0<br>

### Hyperparameter optimization<br>
**L1-regulation** improve the accuracy about 2% without ambiguity introduced (adagrad)

|L1 |1.0E-6    |2.5E-7|0     |2.0E-6
|---|---------:|-----:|-----:|-----:|
|F1 |92.61%    |92.78%|92.44%|92.49%|
|P  |93.59%    |93.53%|93.18%|
|R  |91.65%    |91.89%|91.72%|

**roll_in** has an optimized value 0.95

|roll_in|1    |0.98 | 0.95|0.9  |
|-------|----:|----:|----:|----:|
|F1     |92.58|92.56|92.61|92.54|

**feature_size** 

|Feature_size| 1,000,000| 1,500,000| Feature_hash=False|
|------------|---------:|---------:|------------------:|
|F1          |92.61     |92.64     |92.65              |

**bias** didn't show any luck, modified when max_epochs=100

|bias|0     |0.1   |0.01  |0.001 |
|----|-----:|-----:|-----:|-----:|
|F1  |92.57%|92.52%|92.55%|92.53%|

### Ambiguity Class<br>
Employing the dictionary from Jinho derived from DBPedia, ambiguity class was assigned to each token, leading to an improvement of the accuracy by about 0.5%, with final develop result 93.27% and test result 89.77%.<br>

### Chunk Validation<br>
Chunk Validation didn't help, instead it decrease the accuracy.<br>
```java
N lastNode = null;
for (N node : nodes) {
	String tag = node.getNamedEntityTag();
	if (tag != null) {
		switch (tag.charAt(0)) {
			case 'B':
			case 'U':
			case 'O':
				if (lastNode.getNamedEntityTag() != null) {
					if (lastNode.getNamedEntityTag().charAt(0) == 'I') {
                                lastNode.setNamedEntityTag("L" + lastNode.getNamedEntityTag().substring(1));
                            }
                            else if (lastNode.getNamedEntityTag().charAt(0) == 'B') {
                                lastNode.setNamedEntityTag("U" + lastNode.getNamedEntityTag().substring(1));
                            }
                        }
				break;
			case 'I':
				if (lastNode.getNamedEntityTag() != null
						&& (lastNode.getNamedEntityTag().charAt(0) == 'B'
                            || lastNode.getNamedEntityTag().charAt(0) == 'I')) {
					node.setNamedEntityTag("I"+lastNode.getNamedEntityTag().substring(1));
				}
				else {
					node.setNamedEntityTag("B" + tag.substring(1));
				}
				break;
			case 'L':
				if (lastNode.getNamedEntityTag() != null
                                && (lastNode.getNamedEntityTag().charAt(0) == 'B'
                                || lastNode.getNamedEntityTag().charAt(0) == 'I')) {
					node.setNamedEntityTag("L"+lastNode.getNamedEntityTag().substring(1));
				}
				else {
					node.setNamedEntityTag("U" + tag.substring(1));
				}
				break;
			default:
                        break;
		}
	}
	lastNode  = node;
}
```