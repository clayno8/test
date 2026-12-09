# Test framework

In Medley, load both files. The second one depends on the first.

    (LOAD 'TEST-FRAMEWORK-TRY)
    (LOAD 'TEST-EXAMPLES)



The package has to be UNIT-TEST before the run.

    (IN-PACKAGE "UNIT-TEST")

    (RUN-ALL-TESTS) -- this intitate a runner to run all tests, and will print a message if a test were to fail, and finally print a status message declaring what tests have passed and failed

    (RUN-TEST 'SOME-TEST) -- will individually run a test and will display a message in the order of 
            (NAME-OF-TEST, T or NIL, RETURNED:X ,EXPECTED:Y")

    (DEFTEST "SOME-TEST" (expr) (expected)) - add a test in your session - do not forget to save!
    
    (UNDEFINE-TEST 'TEST-NAME) - to remove a test in your session