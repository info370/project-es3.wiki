**Project Description**  
As college students nearing the end of our undergraduate careers, all four members of this group understand the pressure that comes with finding entry-level employment. In fact, a pilot study we conducted on 26 randomly sampled participants found that 79.1% of them either found or have found the job search process to be stressful to some degree. Our goal is therefore to illuminate the effectiveness of different job search methods so students can allocate their time more productively and ultimately alleviate some of that stress. We’ve scoped our project to focus on University of Washington (UW) Informatics undergraduate students and alumni to reflect our five week timeline.

We’ve contacted the UW Information School’s (iSchool) Career Advisors with a request for an anonymized dataset, which is collected from the iSchool’s post graduation survey. If gaps in the data emerge as we revise our preliminary questions and formulate new ones, we will conduct our own surveys as necessary. The results of our analysis will inform students on how to allocate their time and energy in a way that best supports their end of finding employment. More specifically, results will support decisions regarding which events, electronic platforms, and resources in general to utilize.

**Technical Description**  
Our analysis will be presented to the iSchool in the form of an R Shiny app. We’ll be using various libraries including dplyr, ggplot, and plotly to perform the actual analysis.

Our input will be a dataset regarding the employment rates and job searching strategies of Informatics student. The key relationship we seek to understand is the one between job search resources and employment rate and the graphs we produce will reflect that. We anticipate that other data points may also be relevant to the problem, such as degree option, time spent job searching, and stress experienced while job searching; we will be sure to control for these factors if necessary. From this analysis, we expect to draw conclusions about which factors contribute the most to successful job searches by informatics students. With this new understanding, we will be able to provide recommendations to iSchool students about which resources they should be prioritizing.

There are definitely some data collection and management problems we are both currently and expecting to face. For instance, the iSchool career advisors have indicated to us that they may only be willing to share anonymized data with us which may impact our trends and analysis. We are prepared to conduct our own survey but are also aware that the iSchool community is fairly small and accruing participants for any survey can be difficult. If this is the case, the conclusions we draw may not be generalizable to other technical/non-technical majors, colleges, or universities.

Additionally, our team would like to gain a better understanding of statistical modeling in order to better distinguish between correlated and causally linked variables. We may also need to learn new technologies based on the format or platform we receive the data in and do research on best practices and conventions for creating surveys to reduce the chances of collecting biased or bad data.

**Logistics**

Deadlines

<table>
  <tr>
    <td>Deadline</td>
    <td>Tasks</td>
    <td>Responsible Members</td>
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
    <td>Clean the dataset</td>
    <td>Emily</td>
  </tr>
  <tr>
    <td>Nov 28</td>
    <td>Conduct tests on the data to ensure usability</td>
    <td>Song</td>
  </tr>
  <tr>
    <td>Nov 28</td>
    <td>Draw preliminary conclusions from dataset</td>
    <td>Everyone</td>
  </tr>
  <tr>
    <td colspan="3" align="center"><b>Milestone 3: Model and Analyze Data</b></td>
  </tr>
  <tr>
    <td>Dec 1</td>
    <td>Fit the data to a model</td>
    <td>Everyone</td>
  </tr>
  <tr>
    <td>Dec 2</td>
    <td>Analyze suitability of model and adjust as needed</td>
    <td>Everyone</td>
  </tr>
  <tr>
    <td colspan="3" align="center"><b>Milestone 4: Archive Data</b></td>
  </tr>
  <tr>
    <td>Dec 8</td>
    <td>Create a Shiny application archiving results</td>
    <td>Everyone</td>
  </tr>
  <tr>
    <td>Dec 12</td>
    <td>Present findings to class</td>
    <td>Everyone</td>
  </tr>
</table>  

Team Member Roles

<table>
  <tr>
    <td>Member</td>
    <td>Role</td>
    <td>Responsibilities</td>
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

Risks and Mitigation Plan

<table>
  <tr>
    <td>Risk</td>
    <td>Mitigation Plan</td>
  </tr>
  <tr>
    <td>Team members may not complete their responsibilities in a timely manner/td>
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
    <td>Be prepared with our own survey in case the iSchool data is insufficient </td>
  </tr>
  <tr>
    <td>There exists potential inconsistency among data we collected</td>
    <td>Acknowledge the complexity of the problem we’re addressing and analyze the data to our best ability</td>
  </tr>
</table>