**a. The data in spam.csv file has a class imbalance issue. Usually there are various techniques to handle class imbalance in the data, but the two widely used one are:**

   **1. Original Data**
    ![](https://github.com/sivabuddi/CS5560SivaBuddi/blob/master/ICP12/Figures/Original_Data.png)

   **2.Random Oversampling: Randomly duplicate examples in the minority class.** 
    ![](https://github.com/sivabuddi/CS5560SivaBuddi/blob/master/ICP12/Figures/Up_Sampling1.png)
    
   **3.Random Under sampling: Randomly delete examples in the majority class.**
    ![](https://github.com/sivabuddi/CS5560SivaBuddi/blob/master/ICP12/Figures/Down_Sampling.png)


**b. ICP Tasks:**

   **1. Solve the data imbalance issue with either random Under sampling or random oversampling.**
    ![](https://github.com/sivabuddi/CS5560SivaBuddi/blob/master/ICP12/Figures/Original_Data.png)
    **After Up Sampling**
    ![](https://github.com/sivabuddi/CS5560SivaBuddi/blob/master/ICP12/Figures/Up_Sampling1.png)
    **After Down Sampling**
    ![](https://github.com/sivabuddi/CS5560SivaBuddi/blob/master/ICP12/Figures/Down_Sampling.png)


   **2. Report on new class ratio**

    Down Sampling Ratio of spam / ham is 33 % and 66.6% respectively. By the time, Accuracy is 97.6%

   ![](https://github.com/sivabuddi/CS5560SivaBuddi/blob/master/ICP12/Figures/Acc_Down_Sampling.png)

    Up Sampling Ratio of spam / ham is equal distributed and spam data points rises from 747 to 4825. By the time, Accuracy is 99.6%

   ![](https://github.com/sivabuddi/CS5560SivaBuddi/blob/master/ICP12/Figures/Acc_Up_Sampling.png)    
  
   

   **3. Compare the model performance on this modified data.**

   When we perform sampling original data set, **Over sampling provided better performance(99.2%) compared to down sampling(97.6%)**. See the git repository code for the complete analysis.

   ![](https://github.com/sivabuddi/CS5560SivaBuddi/blob/master/ICP12/Figures/Acc_Up_Sampling.png)    
  
   ![](https://github.com/sivabuddi/CS5560SivaBuddi/blob/master/ICP12/Figures/Acc_Down_Sampling.png)

  
   