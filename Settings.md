																 
                                   1.Adding Maven support												 
                                   2.Adding Maven Repository Path:												 
                                   3.Adding Wsdl generated Class Files to Project												 
                                   4.Making Build Compilation ,on every file change  
1.Adding Maven support:

				Step 1: File->Settings
				Step 2: Under Build,Execution,Deployment
				Step 3: Under Build Tools ->Maven
				Step 4: In the right pane,under "Maven Home directory" set the Maven installation path.
				
2.Adding Maven Repository Path:
				
				Step 1: File->Settings
				Step 2: Under Build,Execution,Deployment
				Step 3: Under Build Tools ->Maven
				Step 4:	Under Local Repository path, provide the maven repository url.

3.Adding Wsdl generated Class Files to Project:
				
				Step 1:File->Project Structure
				Step 2:In the Left pane,Select Modules
				Step 3:In the Right pane,+Add Context Root,and select target->generated and click apply

4.Making Build Compilation ,on every file change Automatically(When Server is not running):
                               
                            Step 1:File->Settings
                            Step 2:In the Left pane,Select Compiler
                            Step 3:In the Right pane,Select the checkbox for "Build Project automatically" and select ok