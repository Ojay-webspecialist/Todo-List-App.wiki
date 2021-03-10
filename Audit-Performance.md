## Analyzing the Performance of Todo-App and a Competitor todo-app 

### Performance of Competitor todo-app using google lighthouse	6.4.0

| Device   | Mobile  | Desktop  |
|---|---|---|
| Performance  | 24%  |73%   |
|  First Contentful Paint	 | 2.2s   | 0.8s  |
|  Speed Index	 | 8.0s  | 1.8s  |
| Largest Contentful Paint	  |9.7s   | 1.2s  |
| Time of Interactive	| 13.5s  |  2.7s |
|  Total Blocking Time	|5,580ms   |  460ms |
| Cumulative Layout Shift| 0.067s  | 0.006s  |
|  Passed audits	| 17  |  23 |
|   |||


### Performance of our todo-app using google lighthouse	6.4.0

| Device   | Mobile  | Desktop  |
|---|---|---|
| Performance  | 24%  |73%   |
|  First Contentful Paint	 | 2.2s   | 0.8s  |
|  Speed Index	 | 8.0s  | 1.8s  |
| Largest Contentful Paint	  |9.7s   | 1.2s  |
| Time of Interactive	| 13.5s  |  2.7s |
|  Total Blocking Time	|5,580ms   |  460ms |
| Cumulative Layout Shift| 0.067s  | 0.006s  |
|  Passed audits	| 17  |  23 |
| Screenshots  |![lighthouse_todo_app_mobile](https://github.com/Ojay-webspecialist/Todo-List-App/blob/master/screenshots/todo_list_me_lighthouse_mobile.png)|![performance_desktop](https://github.com/Ojay-webspecialist/Todo-List-App/blob/master/screenshots/todo_list_me_lighthouse_desktop.png)|

> Opportunity: 
> * use http/2 
> * eliminate render blocking resources
> * Serve image in next gen format e.g use JPEG 2000, JPEG XRS, WEBP

> Diagnostics: 
> * Images elements do not have explicit width and height 
> * Minimize main thread work
> * Avoid doc.write



  |              | Todolistme.app  | Our Todo App |
|---|---|---|
|Requests:	|80	         | 7|
|Transferred:	|1.1 MB	        |  16.9 kb|
|DOM loads:	|3.2 s	        |  656 ms |
|Page loads in:	|8.83 s	    |      1.64 s|
|Resources:   |   3.40 MB       |     36.8 kb|