### Target Audience  
Our target audience is University of Washington students that want to leverage resources and develop skills to find a job more quickly and efficiently. Many students spend a large amount of time using a variety of resources without knowing if this will result in a job.

### Decision Context  
The purpose of our analysis is to recommend what actions students should take in order to receive a job offer more quickly. Specifically, this includes which resources they should use the most and which skills they should prioritize developing in order to improve their job search process.

### Assumptions  
Our initial assumptions were focused on Informatics students, but we expanded our audience to the University of Washington because of the lack of responses we got on our pilot survey. Our initial assumption was that the job search process is stressful for most students. We also assumed that most students would like their job searches to be shorter and require less effort. We thought that many students do not have much knowledge about the most effective techniques for job searching.
 
Once we changed our focus to the University as a whole, we thought that some schools might have a better process, programs, industry network, and preparation in place for students, such as the Business School or the Engineering Schools.

### Dataset
The initial datasets that we were considering were iSchool post-graduation employment survey, Foster School of Business Career Center, and Business Fraternity Alpha Kappa Psi. At this stage, we were still deciding what our audience would be and had not changed our audience to the whole University.

In the middle of October, we emailed iSchool Career Advisor, Dean, requesting access to iSchool post-graduation employment survey data, but due to privacy issues we were denied access. Then, Benji asked Andy to gain access to the data, but he was denied access too. 

We considered the Foster School of Business Career Center dataset, but after looking at the dataset we decided that the data did not meet our need. The Foster School of Business Career Center data contained employment per type of job, salary, field, and education but did not contain any information about what or how students gained the job. As a result of this realization, we decided that we would email Business Fraternity Alpha Kappa Psi. We also created our own pilot survey focusing on Informatics. We were glad later on that we started this process because Business Fraternity Alpha Kappa Psi also did not have the data we needed.

We created two surveys for the pilot because we were targeting two different groups which were current Informatics students and Informatics Alumni. The current students survey contained multiple choices, checkmarks, and a short response questions. We asked about their current class standing, resources they used to find a job, what resources led to a job offer, if they were stressed about finding a job, there primary source of stress, the number of internships they completed, and what was the challenging aspect of finding a job. The Informatics Alumni survey contained checkmarks and multiple choice questions. We asked about their post graduation plans, month and year they graduated, when they received a full time offer, how stressed they were, primary source of stress, what resources they used, and what resources led directly to a job offer.

Our pilot surveys focused on the job search process and stress. These surveys confirmed that the majority of students do experience a lot of stress during the job search process. However, there are many factors that influence the job search process that were not accounted for in these pilot surveys. Our approach to the problem was too simplistic. In order to address the decision context more fully, we needed to collect additional information about other factors that could influence the length of a student’s job search. Therefore, we created another survey that we divided into three sections, which were resources, skills, and demographics. Our new survey attempted to measure four variable types: our target variables, resources, skills, and demographics. 

**Target Variables**  
For the target variables we asked about the type of position, if they had a offer or position currently, and how long the job search process took. We asked them to think the start of the job search to be when they started looking at available jobs and the end to be when they accepted a job offer or today, if they did not have a job offer. 

**Resources**  
We asked about the resources because they change easily. We asked how much did they use various platforms and gave them multiple choice question, where they selected never, rarely, sometimes, and often for each resource. A checkmark question for the platforms that led directly to receiving a job offer for internship or a job. We asked about how many online job postings they applied to and how many career fairs did they attend. In addition, on average how long did they spend on their resume and cover letter. The resources question gave us a understanding of what resources were correlated with gaining an offer. 

**Skills**  
Then, we asked them to self evaluate their skills by rating on a scale of strongly disagree to strongly agree for various statements. The statements were how good are you at writing resumes and cover letters, networking, interviews, domain knowledge, and finding opportunities. In addition, how confident are they at their skills of finding a job, which was a scale of 1 being not at all to 5 being very confident. We asked about their cumulative and major GPAs. How many internships have they done that directly related to their target career path.

**Demographics**
Our final set of questions were about their class standing, major, graduation date, gender, physical appearance and gender identity, and race/ethnicity. The demographic questions were static, which would provided a consistent measure for us to compare our dataset.

### Data Cleaning  
Because we designed our own survey and enforced our own validation, the data cleaning process was fairly minimal and straightforward. We used excel formulas to break lists of variables into separate columns by leveraging the IF and COUNTIF functions. We also converted all categorical data into binary data. We used dplyr to do some of this conversion as well.

### Methods  
**Initial Pilot Survey**  
Our pilot survey was posted on the UW Informatics Undergraduate Association (IUGA) and UW Women in Informatics (Winfo) Facebook group pages. We received 18 responses for the current Informatics survey and 15 responses for the Informatics Alumni survey, for a total of 33 responses. We realized that the survey had unclear questions and lacked confounding and unobserved variables such as outcomes, skills that the job seeker had, networking skills, self efficacy, and domain knowledge. We were focused on analyzing the stress caused during the job search, but after analyzing the dataset we realized that we could not make any strong conclusions of what was the reason behind the stress.

**Change in Decision Context**  
Therefore, we changed our focus from analyzing job search stress for Informatics students to recommending what resources and skills UW students can effectively find a job. We created a survey where we asked the survey responder to answer the survey by thinking about their most recent job search. The survey was broke down into three different sections, which were resources, skills, and demographics to get more specific categorical and ordinal data that led to successful job searching. We made all of the questions required and used answer validation to reduce human error. The survey was answered by UW recent alumni and current students. We posted it on Facebook groups, which were IUGA, Winfo, UW Class of 2019, UW Class of 2018, and UW Class of 2017, but only got 30 responses.

In order to increase the responses we added a draw for a $15 Starbucks gift card and posted again on the same Facebook groups and on our 4 team Facebook pages. We ended up receiving 54 responses to the survey, but we only used 53 of the responses. One of the responders said “too many” for a numeric question before we realized we didn’t set answer validation for that question and therefore we decided to remove that response from our dataset.

### Data Exploration  
First, we made a scatter plot of the number of months spent job searching vs desired employment type to get a sense of any general differences in length between them. Below, job type 1 is internship, job type 2 is part-time, and job type 3 is full time.<sup>[1]</sup>

[[https://github.com/info370/project-es3/blob/master/images/fig1_job-type-v-month.png|alt=octocat]]
Figure 1: Plot of months by number of students at different types of job<sup>[1]</sup>

The scatter plot shows that internships have the highest concentration of short job searches. However, each job type has searches within the entire range of under two weeks to one year or more. 

In order to analyze the job search resources that offer highest rates of a job, we implemented linear regression model. Iterating through the variables, we ran simple linear regression model to discover linear relationships between each resource as an input variable and the months of job searching as an output variable.

Strangely, better major GPA results in more time of getting a job while cumulative GPA has opposite trends. It is not logical to argue that the higher cumulative GPA postpones the duration of job searching. Therefore, we plotted additional GPA graphs with removed values of 0.0.<sup>[2][3]</sup>

[[https://github.com/info370/project-es3/blob/master/images/fig2_gpa-v-month.png|alt=octocat]]
Figure 2: Plot of the Cumulative GPA vs. Months<sup>[2]</sup>

[[https://github.com/info370/project-es3/blob/master/images/fig3_major-gpa-v-month.png|alt=octocat]]
Figure 3: Plot of the Major GPA vs. Months<sup>[3]</sup>

We still see the same trend. One possible explanation is that majors with lower average GPAs also tend to be STEM majors that are associated with lots of job opportunities. For instance, it is much more common to find an English major with a 4.0 in-major GPA than a CSE major with a 4.0 in-major GPA, but most people would still expect CSE majors to find a job more quickly. 

There was a multi-feature problem when we plotted linear regression to find which job search resources are correlated with the highest rates of job offers. For the multi-feature problem, we used regularization to add a penalty on the model’s different parameters in order to decrease the model’s freedom. Thus, our model was less likely to fit the noise and improved the model’s generalization abilities. Among L1, L2, and L1/L2 regularization, we used the L1 regularization, Lasso. The loss function of Lasso is in the form: L = ∑(Ŷi- Yi)2 + λ∑|β| which is the addition of square of a sum of the residuals plus multiplication of Lambda and sum of a number of coefficients.

Utilizing glmnet package, we first modeled mean squared error in Lasso with the variables consisting of months of job searching, hours spent on resume, hours spent on a cover letter, number of career fair attendance, number of application, etc.<sup>[4]</sup>

[[https://github.com/info370/project-es3/blob/master/images/fig4_mse.png|alt=octocat]]
Figure 4: Plot of the Mean Squared Error<sup>[4]</sup>

The x-axis is log(Lambda) and lambda is an input to the model fitting process. The value on the top is the number of coefficients for the linear model that are not zero. As lambda increases, the lasso removes more and more coefficients by setting them to zero. Also, there are two minima for graph: around log(lambda) of -1.3 with the number of non-zero coefficient 6 and the log(lambda) of 0 with the number of non-zero coefficient 1.

With above interpretation, the model is telling that less number of factors makes better result for success in employment. Therefore, we analyzed the coefficient of lasso model in order to observe the pattern.<sup>[5]</sup>

[[https://github.com/info370/project-es3/blob/master/images/fig5_coef.png|alt=octocat]]
Figure 5: Coefficient of lasso model<sup>[5]</sup>

The coefficient of lasso model shows increasing pattern of a number of career fairs student attended, despite decreasing pattern of cumulative GPA and a number of internship. The number of career fairs, cumulative GPA, and the internship are major factors that affect the result of employment. Incorporating the interpretation of the graph<sup>[4]</sup> and the pattern observed in the coefficient of lasso model<sup>[5]</sup>, we plotted correlation between major factors and months.<sup>[6]</sup>

[[https://github.com/info370/project-es3/blob/master/images/fig6_cum-gpa-v-time.png|alt=octocat]]
[[https://github.com/info370/project-es3/blob/master/images/fig6_intern-v-time.png|alt=actocat]]
[[https://github.com/info370/project-es3/blob/master/images/fig6_fair-v-time.png|alt=actocat]]
Figure 6: Correlation between major factors and months<sup>[6]</sup>

The graph<sup>[6]</sup> tells us that more attendance at career fairs results in a higher number of months to find employment. This most likely just means that people who are initially unsuccessful at finding a job will continue going to career fairs, not that attending more career fairs actually makes the job search take longer.

### Decision Tree
Our original model approached our question as a classification problem. Respondents were segmented into two groups: those who accepted a job offer in under 3 months of searching, and those who did not. We chose the 3 month cutoff because about half of respondents fell on one side and half on the other.

[[https://github.com/info370/project-es3/blob/master/images/fig7_og-tree.png|alt=actocat]]

Unfortunately, this model didn't particularly make very much sense. For instance, it suggests if you apply to fewer online job postings but use LinkedIn more, you are more likely to accept a job offer in under 3 months. But logically we expect both factors to be a part of the same strategy - perhaps online-based one - and therefore to be directly as opposed to inversely correlated. In the process of meeting with our mentor, it was brought to our attention that the model might be making confusing suggestions because it was built on data from individuals who could have pursued multiple strategies in their job search.

Our solution was to analyze only individuals who got offers in the first couple months of their job search under the assumption they would have only had the chance to utilize one strategy. We looked for a natural cutoff in the data but found none so four months was chosen arbitrarily. While this method prevents us from analyzing strategies that did not work it allows us to definitively point to the strategies that did work. It didn’t make sense to approach our revised question as a classification problem since all respondents would have fallen in the target group so we approached it as a regression problem instead.

[[https://github.com/info370/project-es3/blob/master/images/fig8_revise-tree.png|alt=actocat]]

While not every aspect of the revised model makes perfect sense, the model's issues - unlike those in the original model - have more to do with our dataset's small sample size than with the model's design itself.

### Limitations 
There are a number of limitations to address in this project. Perhaps most important is the small sample size of the survey. This is due to the short project time span as well as our inability to offer greater incentives that would attract more participants. The participants also self selected into the survey rather than being randomly sampled. Because of the student groups that our project team members had access to, our project has many more responses from informatics majors than from other majors. Additionally, we chose to open the survey to recent graduates as well as current students in an effort to get more responses. This is problematic since the job search processes changes after graduation. Our hope was that the most recent job search for recent graduates would be their search for their first position after graduation, which would have occurred while they were still attending UW. However, we don’t know if this assumption is true. All of these factors mean that our data is not representative of our target population, which is UW undergraduate students. The small sample size also makes it difficult to tell how our findings would change with more data. We have observed some interesting correlations and lack of correlations, but we can’t say for sure if they would become stronger with more data or if they are just a result of noise.   

There are also a number of limitations within the survey design. There are assumptions built into some of  the survey questions, such as the assumption that everyone who is looking for a job will eventually get one even if it takes a really long time. When these assumptions are wrong, it means that some respondents are unable to provide accurate information about their experiences through the survey. Additionally, we don’t have data about which resources were used at different stages throughout the job search process. We also chose to use multiple choice and Likert scale questions to collect a number of the data points. Since we knew it was likely that we would only get a small number of responses, we needed to make sure that essentially all of our data was usable. While these question types reduce bogus answers, they also eliminate responses that would provide more rich data, such as explanations, qualifiers, and alternative answers. We are also assuming that our survey measures the most influential factors in finding a job. While we did expand our range of questions after the pilot survey, there are still a number of factors that can affect job search time such as the number of jobs available, the pool of other applicants, personality, personal appearance, and more that are not measured in our survey.    

### Future Work
An essential step in future work would be to run the analysis on a larger dataset. If the correlations still exist within the larger data set, the findings become more meaningful. Other components of future work involve changes to the methodology. One key change is to have participants take a survey at multiple points during a job search. This would provide data about how resources are used at different points in the job search process. Asking people to reflect back to specific points in time gives unreliable responses, so it really is important that the survey be repeated throughout the job search. The survey questions should also be restructured to remove the built in assumptions that we have identified. With more data, this analysis could have a huge impact on the way undergraduate students approach the job search process.   
