### 1. Perform the following Steps:

**i) Use the source code and change the train/test ratio and compare your findings with original train/test split (80/20). Explain why you are observing these changes (if any).**

## Code for Inspecting and Classifying the data:
![](https://github.com/sivabuddi/CS5560SivaBuddi/blob/master/ICP10/Figures/Code_1.png)
![](https://github.com/sivabuddi/CS5560SivaBuddi/blob/master/ICP10/Figures/Code_2.png)
![](https://github.com/sivabuddi/CS5560SivaBuddi/blob/master/ICP10/Figures/Code_3.png)
![](https://github.com/sivabuddi/CS5560SivaBuddi/blob/master/ICP10/Figures/Code_4.png)


### a) Inspect the data

![](https://github.com/sivabuddi/CS5560SivaBuddi/blob/master/ICP10/Figures/1_Inspect_Dataset.png)

### Observation from Data-set:  
Before and after cleaning the data, frequency of the samples(Before:39768, After: 39586) in the  total corpus almost same i.e., there is significance of the samples among the data overall.

### b) Training and Testing Split (80-20)

![](https://github.com/sivabuddi/CS5560SivaBuddi/blob/master/ICP10/Figures/Testing_80_20_ICP10_1.png)

### c) Training and Testing Split (70-30)

![](https://github.com/sivabuddi/CS5560SivaBuddi/blob/master/ICP10/Figures/Testing_70_30_ICP10_1.png)

### d) Training and Testing Split (60-40)

![](https://github.com/sivabuddi/CS5560SivaBuddi/blob/master/ICP10/Figures/Testing_60_40_ICP10_1.png)

### e) Training and Testing Split (50-50)

![](https://github.com/sivabuddi/CS5560SivaBuddi/blob/master/ICP10/Figures/Testing_50_50_ICP10_1.png)

### Observation from Splitting the data:  
Most occurring informative word is 'outstanding' in any type of splitting which got highest precedence except 50-50. More than 50% of the informative words which  are common for any split i.e, there is significance of those words which helpful to categorize which or good/ pos or bad / neg.


**ii) Also change the validation reviews and run the model again. Report any changes you observe and explain your results.**

### **Reviews altered**

![](https://github.com/sivabuddi/CS5560SivaBuddi/blob/master/ICP10/Figures/2_Code_Reviews.png)


![](https://github.com/sivabuddi/CS5560SivaBuddi/blob/master/ICP10/Figures/2_ICP10_2_Review_Changes.png)

### **Observation:**
 Most of the reviews i alter, it predicts the  correct outcome. But few scenarios, for example Review 2 (highlighted one)  in the output, predict the outcome to be  **pos** instead of **neg**.
