 To-do app Url : https://johnchal711.github.io/todo/index.html

***

Competitor app Url :  http://todolistme.net.
***

To audit the to-do app we have used the  Developer Tools in Google Chrome browser on a windows 10 home machine and from chrome dev tools we have used Lighthouse. <br>
Lighthouse is an open-source, automated tool for improving the quality of web pages. You can run it against any web page, public, or requiring authentication. It has audits for performance, accessibility, progressive web apps, SEO, and more. <br>
The way Lighthouse is calculating the app performance is by using a Progressive Web App score.<br>
Lighthouse returns a Progressive Web App (PWA) score between 0 and 100. 0 is the worst possible score, and 100 is the best. The PWA audits are based on the Baseline PWA Checklist, which lists 14 requirements<br>
In order to have results that are close to reality, we had to upload the to-do app on a web server, for this purpose we have used GitHub pages.
GitHub Pages lets you turn GitHub repositories into websites that showcase your portfolio, your projects, their documentation, or anything else you want to share with the world.<br>
The audit reports performed with lighthouse were performed using both devices, desktop, and mobile.<br>
The performance of the to-do app was done after the comparison of its results to its competitor.<br>
### For the desktop devices the results are the following :<br>

| Test Description       | to-do app   | Competitor    |
| :---                   |    :----:   |          ---: |
| Overall performance    |    16       |     18        |
| CPU/Memory Power       |    136      |     118       |
| Speed Index            |    8.0s     |     18.3s     |
| First CPU Idl          |    14.1s    |     30,3s     |

* Fast page load, due to the reason that it is implemented using Html, CSS, and javascript technologies.
* The overall performance for the to-do app was 16 and for the competitor, the site was 18
* The amount of memory needed is lower than its competitor.
* The CPU/Memory Power was found 136 and for the competitor was 118
* The Speed Index was found 8.0s and the competitor 18.3s.
* First CPU Idle was found 14.1s and for the competitor was fund 30,3s.
* The application is of a simple design, without anything heavy or complicated to be load and to cause some sort of malfunction
### For the mobile devices the results are the following :<br>

| Test Description       | to-do app   | Competitor    |
| :---                   |    :----:   |          ---: |
| Overall performance    |    10       |     19        |
| CPU/Memory Power       |    131      |     123       |
| Speed Index            |    9.03s    |     34.6s     |
| First CPU Idl          |    16.1s    |     44,1s     |

* Fast page load, due to the reason that it is implemented using Html, CSS, and javascript technologies.
* The overall performance for the to-do app was 10 and for the competitor, the site was 19
* The amount of memory needed is lower than its competitor.
* The CPU/Memory Power was fount 131 and for the competitor was 123
* The Speed Index was found 9.3s and the competitor 34.6s.
* First CPU Idle was found 16.1s and for the competitor was fund 44,1s.
The application to-do app in its mobile version is following the same principals of the desktop version with a simplicity in design, without anything heavy or complicated to be load and to cause some sort of malfunction.
### Audit Conclusion :
The overall performance of the to-do app is proven better in both version desktop and mobile of the app than its competitor.
