Hi!
This is my first article on understanding of R-Programming and utilized "TITANIC" dataset from Kaggle for preliminary analysis and visualization using Basic R-Programming.

1. Passenger Demographics

The age distribution shows that most passengers were young to middle-aged adults, with fewer children and elderly travelers.

There is a slight right-skew, indicating some older passengers, but the majority were between 20–40 years old.

2. Fare Distribution and Socio-Economic Stratification

The fare distribution is heavily right-skewed, with most passengers paying low fares for 3rd-class tickets.

A small number of passengers paid very high fares, representing wealthy 1st-class travelers.

Boxplots by class and survival reveal that higher fare passengers generally had better survival chances, highlighting socio-economic disparities.

3. Passenger Class (Pclass)

The largest group of passengers belonged to 3rd class, followed by 1st and 2nd classes.

Higher class passengers (1st class) not only paid more but also had higher median fares and better access to lifeboats, reflected in higher survival rates.

4. Gender and Survival

There were more male passengers than females.

Women and children had significantly higher survival rates, consistent with the “women and children first” evacuation policy.

Boxplots and barplots show clear survival disparities by gender.

5. Port of Embarkation

Most passengers boarded at Southampton, while Cherbourg and Queenstown contributed smaller proportions.

Embarkation port also shows slight correlations with class and fare, with higher-class passengers more likely to board at Cherbourg.

6. Survival Patterns

Overall survival was less than 40%, highlighting the tragedy’s high mortality.

Survival was strongly influenced by gender, class, and fare:

Women in higher classes had the highest survival rates.

3rd-class men and lower-fare passengers had the lowest survival rates.

7. Key Insights from Visualizations

Histograms revealed age and fare distributions, emphasizing skewness and outliers.

Boxplots showed fare disparities across classes and survival status, and highlighted outliers (very high fares).

Barplots summarized categorical variables (Survival, Sex, Fare category, Embarked, Class) and revealed patterns in survival and passenger composition.

Overall Summary

The Titanic dataset analysis demonstrates that survival was heavily influenced by socio-economic status, class, gender, and fare paid. Wealthier, higher-class passengers and women were more likely to survive, while lower-class, lower-fare passengers, particularly men, had the lowest survival chances. The dataset highlights demographic, social, and economic disparities among the passengers and provides a clear example of how data visualization can uncover patterns in complex historical data.
