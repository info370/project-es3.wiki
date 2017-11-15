### Project Description
As college students nearing the end of our undergraduate careers, all four members of this group understand the pressure that comes with finding entry-level employment. In fact, a pilot study we conducted on 26 randomly sampled participants found that 79.1% of them either found or have found the job search process to be stressful in some degree. Our goal is therefore to illuminate the effectiveness of different job search tools and techniques in an effort to alleviate some of that stress. The students and Universities are impacted by these tools and techniques flaws because talented graduates may not be selected to be seen by hiring managers. Therefore, the companies that are hiring and students are affected by these systemic problems. We’ve scoped our project to focus on University of Washington (UW) Informatics undergraduate students and alumni to reflect our five week timeline.

We’ve contacted the UW Information School’s (iSchool) Career Advisors with a request for an anonymized dataset, which is collected from the iSchool’s annual employment survey. If gaps in the data emerge as we revise our preliminary questions and formulate new ones, we will conduct our own surveys as necessary. The results of our analysis will inform iSchool administrators on how to allocate resources in a way that best supports students seeking employment. While we hope the iSchool has an intrinsic investment in this issue, it’s worth noting that increasing post graduation employment rates will cyclically increase interest in and funding for the iSchool. Therefore, the iSchool would be interested in our analysis because it would provide insight into systemic problems.

This project will support decisions regarding the effectiveness of the current recruiting process for students to gain an offer in a timely and efficient manner. In addition, it can provide insight into methods for helping students who are stressed during the recruiting process. It would support decisions on what events, programs, and platforms are most effective and which need improvement. It may also point to further steps such as if the iSchool needs to host workshops or classes for students regarding the hiring process to reduce the stress that students experience.   

### Technical Description
Our analysis would be presented to the iSchool through a Shiny app. A data collection challenge we are facing is the Career Advisors do not want to share their raw data because the data is not anonymized. Therefore, depending on how anonymized the data is it may impact our trends and analysis. Another data collection challenge, we face is the size of the sample data because it may be small due to the lack of iSchool students participates. Management challenge we face is that the survey may not be filled by variety of students, which adds biases to our dataset. 

When conducting analysis, our input is a dataset of employment rate of Informatics student provided by the iSchool career advisors. The output will be the relationship between the different data points and employment, such as a bar graph of employment rate by degree option - Data Science, HCI, IA, Information Assurance and Cybersecurity. Other potential outputs include bar graphs of employment rate by interdisciplinary fields and scatter plots of salary range by interdisciplinary fields. The key relationship we seek to understand is the relationship between job search resources and employment rate - which resources are most effective at helping students find employment? We anticipate that other data points are also relevant to the problem, such as degree option, time spent job searching, and stress experienced while job searching. From this analysis, we expect to draw conclusions about which factors contribute the most to successful job searches by informatics students. With this new understanding, we will be able to provide recommendations to the iSchool about which resources they should emphasize and expand. We will also be able to give recommendations to students about which resources they should be utilizing the most. 
The technical skills that the team will learn and use is R and its libraries such as dplyr, ggplot, shiny, and plotly. We will have to gain an understanding of how modeling works and avoid unrealistic conclusions, such as pointing to causation rather than correlation. Another technical skill we will explore is data cleaning for the data we receive. We may need to learn new technologies based on the format or platform we receive the data in. We will have to do research on best practices and conventions for creating surveys to reduce the chances of collecting bias or bad data.

A challenge we will face is the that the iSchool population is fairly small, which could impact our overall conclusion only applying to a subgroup of the iSchool or only the iSchool. The conclusions may not be generalizable to other technical/non-technical majors, colleges, or universities. Another challenge is that the data cleaning process may take majority of our time. Our team may struggle to learn the various libraries in R. We may not receive the data from the iSchool in a format that is useful for our analysis.  

### Logistics

**Deadlines**  

<table>
  <tr>
    <td><b>Deadline</b></td>
    <td><b>Tasks</b></td>
    <td><b>Responsible Members</b></td>
  </tr>
  <tr>
    <td colspan="3" align="center"><b>Milestone 1: Collecting Datasets</b></td>
  </tr>
  <tr>
    <td>Nov 8</td>
    <td>Create a survey as a backup for not receiving data from the iSchool</td>
    <td>Sarah</td>
  </tr>
  <tr>
    <td>Nov 8</td>
    <td>Post the survey on the IUGA page</td>
    <td>Song</td>
  </tr>
  <tr>
    <td>Nov 8</td>
    <td>Gain access to the data from iSchool</td>
    <td>Sukhman</td>
  </tr>
  <tr>
    <td>Nov 12</td>
    <td>Review the feedback from the professors regarding the proposal</td>
    <td>Everyone</td>
  </tr>
  <tr>
    <td>Nov 20</td>
    <td>Shut the survey down and download the data</td>
    <td>Sarah</td>
  </tr>
  <tr>
    <td colspan="3"align="center"><b>Milestone 2: Prepare the Dataset</b></td>
  </tr>
  <tr>
    <td>Nov 24</td>
    <td>Have a clean version of the dataset</td>
    <td>Emily</td>
  </tr>
  <tr>
    <td>Nov 28</td>
    <td>Conduct test on the data to make sure that the data is usable</td>
    <td>Song</td>
  </tr>
  <tr>
    <td>Nov 28</td>
    <td>Make sense of the dataset</td>
    <td>Everyone</td>
  </tr>
  <tr>
    <td colspan="3"align="center"><b>Milestone 3: Predictive Model</b></td>
  </tr>
  <tr>
    <td>Dec 1</td>
    <td>Have a final version of the model prediction</td>
    <td>Everyone</td>
  </tr>
  <tr>
    <td colspan="3" align="center"><b>Milestone 4: Visualizing Dataset</b></td>
  </tr>
  <tr>
    <td>Dec 1</td>
    <td>Create visualizes using the Shiny app</td>
    <td>Everyone</td>
  </tr>
  <tr>
    <td colspan="3" align="center"><b>Milestone 5: Archive Data</b></td>
  </tr>
  <tr>
    <td>Dec 8</td>
    <td>Artifacts</td>
    <td>Everyone</td>
  </tr>
  <tr>
    <td>Dec 12</td>
    <td>Presentation</td>
    <td>Everyone</td>
  </tr>
</table>  

**Team Member Roles**  

<table>
  <tr>
    <td><b>Member</b></td>
    <td><b>Role</b></td>
    <td><b>Responsibilities</b></td>
  </tr>
  <tr>
    <td>Emily Zhai</td>
    <td>Data Analytics & Project Manager</td>
    <td>Cleaning and filter data; Identify, analyze, and interpret trends or patterns</td>
  </tr>
  <tr>
    <td>Eui Yul Song</td>
    <td>Data Analytics</td>
    <td>Interpreting data and analyzing result using statistical techniques</td>
  </tr>
  <tr>
    <td>Sarah Loftis</td>
    <td>Data Analytics</td>
    <td>Implementing data analysis, data collection systems</td>
  </tr>
  <tr>
    <td>Sukhman Tiwana</td>
    <td>Data Analytics & Public Relations</td>
    <td>Acquiring data from various data sources and maintaining databases</td>
  </tr>
</table>  

**Risks and Mitigation Plan**  

<table>
  <tr>
    <td><b>Risk</b></td>
    <td><b>Mitigation Plan</b></td>
  </tr>
  <tr>
    <td>Team members may not complete their responsibilities in a timely manner</td>
    <td>Team members hold each other accountable for assigned tasks and communicate any delays through slack and messenger</td>
  </tr>
  <tr>
    <td>The iSchool will not provide us with enough data from their employment survey because of the need for anonymity</td>
    <td>Conduct our own survey</td>
  </tr>
  <tr>
    <td>If we have to conduct our own survey, we do not receive a response from a large number of participants</td>
    <td>Post the survey early to allow a long response window</td>
  </tr>
  <tr>
    <td>We realize later in the quarter that the data we cleaned and analyzed does not provide us any insight into our problem</td>
    <td>Be prepared with our own survey in case the iSchool data is insufficient</td>
  </tr>
  <tr>
    <td>There are inconsistencies in the data we collect</td>
    <td>Acknowledge the complexity of the problem we’re addressing and analyze the data to our best ability</td>
  </tr>
</table>