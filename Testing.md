# Final Testing Plan
The following document describes the process which you need to go through in order to complete the testing process.

## 1. Phases:
1. Unit Testing Phase
2. Integration Testing Phase
3. End to End Testing Phase
4. Usability Testing Phase

## 2. Steps to be performed at Phases 1 and 2 (Jest):
1. Libraries and modules are written and implemented, whereafter tests need to be written by the involved developer(s).
2. Upon completed implementation and written tests, the tester will review the modules and libraries and determine whether the tests are adequate or if more tests are needed, also providing Quality Assurance.
3. Once reviewed and the tests are proper and complete, the tester will log the results of each test using the protocol defined on the next page.
4. No module or library may leave the current phase or be pushed until a tester has reviewed and logged the results for the test.

## 3. Steps to be performed at Phase 3 (Cypress):
1. Testers will coordinate to effectively test the system’s features from start to end, ensuring the expected functionality is achieved.
2. More details on steps to follow in next Sprints.

## 4. Steps to be performed at Phase 4:
1. Testers will coordinate to test the UI and feel of the system, ensuring it delivers aesthetical as well as functional quality and testing the system’s usability.
2. More details on steps to follow in next Sprints.

## 5. Protocol for logging tests:
**Format:**
```
Commit Hash:         42eeff
Status: 	     Passed/Failed
Date:		     yyyy/mm/dd
Tester(s):	     Bob Ross, Ben Stiller
Developer(s):	     Timbur Lee
Description:         Commit Title if passed and Error explanation if failed (short)
```

## 6. Procedures for tests:
1. **Pass:**
    i.	 Log the test with the given format.
    ii.	 Move the segment to the next phase if applicable.

2. **Fail:**
    i.	 Log the test with the given format.
    ii.	 Open a GitHub Issue with the same format and titled “Failed Test:<Pull Request Title>”.
    iii. Notify the involved developer(s).
    iv.	 Await valid and passed test results then close the GitHub Issue (only allowed by testers).
    v.	 Follow “Pass” step




![image](https://user-images.githubusercontent.com/58931477/159789142-3a5a17a1-2028-4ee2-81c5-da2713fe773b.png)
![image](https://user-images.githubusercontent.com/58931477/159789213-e746223f-d23f-4b16-adff-fdf0512be696.png)
![image](https://user-images.githubusercontent.com/58931477/159789318-b3bfef5a-d97f-4dc2-b2a8-58ab3ce65185.png)

## 2. Jest setup and how to guide (u20586737 has a document ready, will add it later today)



