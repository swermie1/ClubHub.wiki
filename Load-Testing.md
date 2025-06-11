The tool we used for load testing is Jmeter. We tested 4 different cases:

1) Logging in to the app. The scenario tested was 100 users trying to log in over a period of 5 seconds
2) Getting a club. The scenario tested was 100 users trying to access a club over a period of 5 seconds
3) Getting a club event. The scenario tested was 100 users trying to access a club event over a period of 5 seconds
4) Getting a club post. The scenario tested was 100 users trying to access a clubpost over a period of 5 seconds

All of these 4 test cases ran concurrently, and the system was app was handle all of them appropriately with a 0% error rate.
The following is a snapshot of the results of our tests

![image](https://github.com/Om-Sevak/ClubHub/assets/157065119/113f52f0-c164-4310-bdbb-f0d177bfe101)

One bottleneck that we came across when load testing is that once more concurrent users were added, response times became slower, but successful responses were still received

The .jmx file for our tests can be found in the /server/test/load/ folder in our repo
