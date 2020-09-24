# Consumer Tests
Please scroll to the right to view the full test information including test data

<Test ID	Scenario Name	Description	Requirement ID	Demonstrator Patient ID	Provider Test?
GPC-ARHTML-01-TEST	Patient tracing – Success Scenario	
GivenI have traced a Patient (as per the recommended means in GPC API spec) in the last 24 hours
When I try to retrieve a patient’s record from its registered GP practice
Then I am able to retrieve patient’s record	GPC-ARHTML-01	9658218873	
GPC-ARHTML-02-TEST	Patient tracing – Exception Scenario	
Given I have NOT traced a Patient (as per the recommended means in GPC API spec) in the last 24 hours
When I try to retrieve a patient’s record from its registered GP practice
Then I am NOT able to retrieve patient’s record	GPC-ARHTML-02	9658218873>
