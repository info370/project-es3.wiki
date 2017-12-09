### Project Description
As college students nearing the end of our undergraduate careers, all four members of this group understand the pressure that comes with finding entry-level employment. A wide variety of resources are available for University of Washington (UW) iSchool students looking for jobs, including many provided by the iSchool and UW, as well as third party sites like LinkedIn. However, a pilot study we conducted on 26 self-selected participants from the UW iSchool showed that 79.1% still found the job search process to be stressful. Our goal is therefore to illuminate the effectiveness of different job search resources so that students can allocate their time most productively. Our target audience is UW Informatics undergraduate students. The main decision we aim to support for this audience is which job search resources students should use in order to get a job offer in the shortest amount of time. Towards that goal, we will answer three sub questions. First, which job search resource(s) had the highest rate of leading directly to a job offer? Second, which job search resource is used the most, and how often does this resource lead directly to a job offer? Lastly, is there a correlation between which job search resources a student uses and how soon before or after graduation they receive a job offer?    

We contacted iSchool Career Advisors with a request for an anonymized dataset, which is collected from the iSchool’s post graduation survey. They unfortunately denied our request due to privacy issues. We considered using a variety of other sources, such as data from the UW Foster School of Business Career Center and from LinkedIn, but ultimately believe that these datasets will not address the core question our group is interested in: which job search resources are correlated with the highest rates of job offers. Even the original iSchool dataset that we requested wouldn’t satisfactorily address this question. We have found some reports that look at the effectiveness of university career services on a national level, but none that provided a dataset. Additionally, we really are interested in comparing the unique resources available to UW iSchool students, such as iCareers and Husky Jobs, and in order to do this we need data specific to UW. Because of our inability of find a dataset that addresses our decision context, we believe that our proposed research and analysis is novel and will lead to previously unavailable insights. 

Because of these specific requirements for our dataset, our group is collecting data by conducting a survey. The population that we are sampling from is UW Informatics current students and alumni. We have already posted the survey to the UW Informatics Undergraduate Facebook group, which is the same group that we used to conduct our pilot study. Participants will self select into the study, so it is not a random sample. Given that we have limited time to conduct the survey and no funding to incentivize it, we believe that this is still the best sampling method to reach the most participants to ensure that we have enough data. We are also looking into the possibility of sending the survey out to an existing listserve of Informatics students who have opted in to help as research participants. In creating the survey, we attempted to use the best practices we have learned about conducting qualitative research.   

### Technical Description 
Our analysis will be presented to the iSchool in the form of an R Shiny app. We’ll be using various libraries including dplyr, ggplot, and plotly to perform the actual analysis.

Our input will be a dataset - collated from an original survey - regarding the employment rates and job searching strategies of Informatics students. Our inability to find a relevant, existing dataset is both a testament to the novelty of our research and the driving reason we’ve decided to conduct an original survey. The key relationship we seek to understand is the one between job search resources and employment rate and the graphs we produce will reflect that. The data we will have to inform is graduation date, offer receiving date, and career resources of the students. The types of our survey are twofold: Alumni Employment Survey and Current Student Survey. Alumni Employment Survey will ask “What were your plans for after graduation?”, “What month and year did you graduate?”, “When did you get your offer for a full time position?”, “Was the job search process stressful?”, and “Which career resources led directly to a job offer?”. On the other hand, the example questions of Current Student Survey are “What is your current class standing?”, “What career resources have you used to find a job or internship?”, “Which career resources led directly to a job offer?”, “Are you stressed about finding a job for after graduation?”, and “How many internships or career-related jobs have you had during your time at UW?”. We anticipate that other data points may also be relevant to the problem, such as degree option, time spent job searching, and stress experienced while job searching; we will be sure to control for these factors if necessary. From this analysis, we expect to draw conclusions about which factors contribute the most to successful job searches by informatics students. With this new understanding, we will be able to provide recommendations to iSchool students about which resources they should be prioritizing.

There are definitely some data collection and management problems we are both currently and expecting to face. For instance, the iSchool career advisors have indicated to us that they may only be willing to share anonymized data with us which may impact our trends and analysis. We are conducting our own survey but are also aware that the iSchool community is fairly small and accruing participants for any survey can be difficult. This management challenge we face adds biases, uncertainty, and variability to our dataset. The conclusions we draw may not be generalizable to other technical/non-technical majors, colleges, or universities.

Additionally, our team would like to gain a better understanding of statistical modeling in order to better distinguish between correlated and causally linked variables. We may also need to learn new technologies based on the format or platform we receive the data in and do research on best practices and conventions for creating surveys to reduce the chances of collecting biased or bad data.  

### Logistics

**Deadlines**  

<table>
  <tr>
    <th>Deadline</th>
    <th>Tasks</th>
    <th>Responsible Members</th>
  </tr>
  <tr>
    <td colspan="3" align="center"><b>Milestone 1: Collecting Datasets</b></td>
  </tr>
  <tr>
    <td>Nov 8</td>
    <td>Create a survey for Info undergraduates and alumni</td>
    <td>Sarah</td>
  </tr>
  <tr>
    <td>Nov 8</td>
    <td>Post the survey on the IUGA page</td>
    <td>Song</td>
  </tr>
  <tr>
    <td>Nov 14</td>
    <td>Review and implement feedback regarding the proposal</td>
    <td>Everyone</td>
  </tr>
  <tr>
    <td>Nov 16</td>
    <td>Track number of responses and take action if too few</td>
    <td>Everyone</td>
  </tr>
  <tr>
    <td>Nov 20</td>
    <td>Shut the survey down and download the data</td>
    <td>Sukhman</td>
  </tr>
  <tr>
    <td colspan="3"align="center"><b>Milestone 2: Prepare the Dataset</b></td>
  </tr>
  <tr>
    <td>Nov 21</td>
    <td>Clean the data (we expect the data will be relatively clean because we defined the bound of the survey ourselves)</td>
    <td>Emily</td>
  </tr>
  <tr>
    <td colspan="3"align="center"><b>Milestone 3: Predictive Model</b></td>
  </tr>
  <tr>
    <td>Nov 23</td>
    <td>Create preliminary model from the data</td>
    <td>Everyone</td>
  </tr>
  <tr>
    <td>Nov 24</td>
    <td>Test the predictive error of the model and iterate</td>
    <td>Everyone</td>
  </tr>
  <tr>
    <td>Nov 28</td>
    <td>Finalize model prediction</td>
    <td>Everyone</td>
  </tr>
  <tr>
    <td colspan="3" align="center"><b>Milestone 4: Visualizing Dataset</b></td>
  </tr>
  <tr>
    <td>Dec 1</td>
    <td>Finalize visualization in Shiny app</td>
    <td>Everyone</td>
  </tr>
  <tr>
    <td colspan="3" align="center"><b>Milestone 5: Archive Data</b></td>
  </tr>
  <tr>
    <td>Dec 8</td>
    <td>Archinve findings</td>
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
    <th>Member</th>
    <th>Role</th>
    <th>Responsibilities</th>
  </tr>
  <tr>
    <td>Emily Zhai</td>
    <td>Data Analytics & Project Manager</td>
    <td>Cleaning and filter data; Identify, analyze, and interpret trends or patterns</td>
  </tr>
  <tr>
    <td>Eui Yul Song</td>
    <td>Data Analytics & Social Outreach</td>
    <td>Interpreting data and analyzing result using statistical techniques</td>
  </tr>
  <tr>
    <td>Sarah Loftis</td>
    <td>Data Analytics & English Major</td>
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
    <th>Risk</th>
    <th>Mitigation Plan</th>
  </tr>
  <tr>
    <td>Team members may not complete their responsibilities in a timely manner</td>
    <td>Team members hold each other accountable for assigned tasks and communicate any delays through slack and messenger.</td>
  </tr>
  <tr>
    <td>If we have to conduct our own survey, we do not receive a response from a large number of participants</td>
    <td>Post the survey early and on multiple channels. Take directed action if survey responses remain low mid project.</td>
  </tr>
  <tr>
    <td>We realize later in the quarter that the data we cleaned and analyzed does not provide us any insight into our problem</td>
    <td>Be prepared with additional data sources. Be open to following alternative leads and potentially answering a slightly different research question.</td>
  </tr>
  <tr>
    <td>There are inconsistencies in the data we collect</td>
    <td>Acknowledge and document the specific complexities, biases, etc. Analyze the data to the best of our ability.</td>
  </tr>
</table>