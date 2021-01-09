The following is a list of tasks and dependencies listed on a predecessors table with the estimated days by which the task would take to completion.

| 	Task |	Predecessors	| Days |
|------------|-------|--------|
|Planning	|  
|1.1	Identifying requirements	| 1 | 1 |
|1.2	Identifying entities and attributes	| 1.1 |	1 |
|1.3	Identifying project name	| 1.1	| 1 |
|1.4	Identifying project scenarios	| 1.1,1.2	| 1|
|Designing|	
|2.1	Designing of database ERD 	 |1.2	|1 |
|2.2	Designing of use case diagrams	 |1.1	|1 |
|2.3	Designing of business logic MVC	|1.1	|1 |
|2.4	Designing of (UI) user interface	 |1.1	|1 |
|Implementation	|
|3.1	Database creation and logical design	 |2.1	|3 |
|3.2	Normalization	 |2.1	|2 |
|3.3	System Implementation	 |2.4,3.1	|14 |
|Testing|	
|4.1	Testing system units 	|3.1,3.2,2.4	|4 |
|4.2	Testing the system as whole	|4.1	|2 |
|4.3	Demonstration of the implemented system	|4,2	|1 |
|Deployment	|
|5.1	Deployment of implemented system	|3.*, 4.1, 4.2	|1 |
|Marketing	|		
|6.1	advertising the project	|4.2	|2 |
|6.2	Finding investors for the project	|4.2	|2 |
			
