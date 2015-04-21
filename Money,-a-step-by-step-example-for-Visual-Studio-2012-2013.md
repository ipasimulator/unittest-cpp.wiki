# 0. Setting up your project

In my opinion, with access to source control and your compiler you should be able to build any application you have the source to. No arcane batch files, no hunting around other dev's PCs for various shared libraries. UnitTest++ extends that rule by requiring you to have something that will build your project files for consumption by your compiler. This is [CMake](http://www.cmake.org/). So we need to install CMake. On Windows you can download an installer from the developers website. For MacOS users with Homebrew I am reliably informed you can use `brew install cmake` and Ubuntu it is `sudo apt-get install cmake`. If you use a different flavour of Linux then change `apt-get` to your package manager of choice.

Before we can begin development we need to create a project. Project creation, layout and methods are all very personal. This is just my way and you can follow this method or not. Most of this should be old news to you anyway. 
* Open up bash (or your favourite command line editor of choice) and navigate to where you do your development. I will use the `Documents\Visual Studio 2012\Projects\`. 
* Create a git project and call it `Money`. This is done easily by typing `git init Money`. You should be given a message that Git has initialized an empty repository for you.
* Change into that directory.
* Still at the command prompt type `git submodule add git://github.com/unittest-cpp/unittest-cpp.git ext/unittest++`. This will add UnitTest as a submodule to your Money project.
* Now commit this admittedly minor change. I commit often.
* Now create a CMakeLists.txt. In Windows a quick way of opening an explorer window is to type `start .` followed by <kbd>Enter</kbd>.
* Into this we need to add the standard boiler plate code for CMake: The minimum version allowed and the project title.
```
CMAKE_MINIMUM_REQUIRED(VERSION 2.8)
PROJECT(Money)
```
To this we then need to tell CMake that there is an third party library to compile. Add the following line to CMakeList:

---

## OLDER PAST THIS LINE - UNDER CONSTRUCTION
* Fire up Visual Studio 2013 and create a new blank solution for Money.
* Into this create a solution folder and call it `ext`. Into this open the UnitTest++ project and (optionally) the TestUnitTest++ project.
* If you press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> it should now build presenting you with the following message:
```
...
2>  TestUnitTest++.vcxproj -> c:\users\graham.reeds\documents\visual studio 2013\Projects\Money\Debug\TestUnitTest++.exe
2>  Success: 243 tests passed.
2>  Test time: 0.25 seconds.
========== Build: 2 succeeded, 0 failed, 0 up-to-date, 0 skipped ===
```

### Test first
* Add a console application to the solution and call it `TestMoney`.
* Rename the TestMoney.cpp to Main.cpp. I always do.
* Add the following code to it. Note it won't compile yet.
```cpp
#include "UnitTest++.h"
TEST(CheckBuild)
{
	CHECK(false);
}
int main(int, char*[])
{
	return UnitTest::RunAllTests();
}
```
* Open the project options and switch to All Configurations.
* Add the location of the UnitTest++ src folder remembering to replace the hard-coded path with the `$(SolutionDir)` macro.
* On the post-build event page add `"$(TargetPath)"` - the quotes are important.
* Finally on the common properties tab add the reference to UnitTest++ project.
* This should now allow the build to go ahead and give you a message that 1 test failed.
* Switch the `false` to `true` and the test will pass.
 
### Code second
* Add a new Money project to the Money solution of a DLL exporting the symbols.
* Open the TestMoney properties and add a reference to the new Money project.
* This adds a whole host of example exports which are useful to learn from but are second nature to us hardcore coders. So remove them.
* In Money.h edit it so it looks like the following code:
```cpp
#pragma once

#ifdef MONEY_EXPORTS
#define MONEY_API __declspec(dllexport)
#else
#define MONEY_API __declspec(dllimport)
#endif

class MONEY_API Money 
{
public:
	Money(void);
};
```
* Now we’re ready to write our first real test. A test is composed of three parts:
	* setting up datas used by the test
	* doing some processing based on those datas
	* checking the result of the processing
* Test-Driven Development always starts with your test code first!  All of our test code will be written in TestMoney.cpp, so add that to the TestMoney project. 
* First, include both "UnitTest++.h" and "Money.h" to the TestMoney source file.
* Then add a `TEST()` for the constructor. This is going to take an amount given as a float.
* This will then check that the amount and the stored amount are similar to within a predetermined tolerance.
* This however will not compile as the TestMoney application has no knowledge of the Money DLL. Let's fix that by modifying the project properties:
	* Add a reference to the Money project.
	* Add the path to Money in the additional include directories parameters.
* Now the issues remaining are with the code. Intellisense will be telling you that there are no constructors that match that described and that `.getAmount()` does not exist yet.
```cpp
#include "UnitTest++.h"
#include "Money.h"
 
TEST(TestConstructorAmount)
{
	const float amount = 123.456f;

	Money money(amount);

	CHECK_CLOSE(amount, money.getAmount(), 0.01f);
}
``` 
* We now need to add the implementation for Money so it doesn't fail to compile. Modify the Money.h file to add a constructor that takes a pair of parameters and a function called `getAmount()`. It should look like the following code:
```cpp
...
class MONEY_API Money 
{
public:
	Money(float amount)
		: amount_(amount_) // this is a bug
	{
	}

	float getAmount() const
	{
		return amount_;
	}

private:
	float amount_;
};
``` 
* We can now build TestMoney and have it automatically run the tests for us. However there is a (deliberate) error in the constructor initializer list. 
``` 
Error	1	error : Failure in TestConstructorAmount: Expected 123.456 +/- 0.01 but was -1.07374e+008	c:\users\graham.reeds\documents\visual studio 2013\projects\money\testmoney\testmoney.cpp	10	1	TestMoney
``` 
* Within MoneyTestApp.cpp, the CHECK_CLOSE() macro allows us to check floats within a tolerance and outputs the amount and the expected amount if they are not within the tolerance given. 
* Double-clicking the error will take you to the assertion that checks the amount of the constructed money object. The report indicates that amount is not equal to expected value. Fix that and recompile:
```
...
2>  TestMoney.vcxproj -> c:\users\graham.reeds\documents\visual studio 2013\Projects\Money\Debug\TestMoney.exe
2>  Success: 2 tests passed.
2>  Test time: 0.00 seconds.
========== Build: 2 succeeded, 0 failed, 2 up-to-date, 0 skipped ==========
``` 
* Notice that you see the number of tests run and the amount of time all of the tests took to run.

###Adding more tests
* A money class is just a value without a currency. So let's add currency to the class. Like we always should  we write our tests first and compile:
```cpp
...
TEST(TestConstructorCurrency)
{
	const float			amount = 123.456f;
	const std::string	currency = "UTD";

	Money money(amount, currency);

	CHECK(money.getCurrency() == currency);
}
``` 
* We get an two errors saying there is no overloaded constructor that takes two parameters and the other saying there is no `getCurrency()` method. Let's add them:
```cpp 
...
	Money(float amount, std::string currency)
		: amount_(amount)
		, currency_(currency)
	{
	}
...
	std::string getCurrency() const
	{
		return "";
	}

private:
	float amount_;
	std::string currency_;
};
``` 
* Try to build and you obviously get an error since much like `getAmount()` `getCurrency()` method is returning bogus data instead of `currency_`. Fix that and the tests will pass.
* We now have a question. What happens if a developer creates a money object with the single parameter version and then calls `getCurrency()`. This would be a disaster. Do we change the single parameter constructor or add a new two parameter version? It has been decided by a business analyst that the default currency is a Test Driven Dollar, so if the single constructor version is used then the amount will be in TD Dollars but if the two parameters version is used then the currency will be that provided. Add a new failing test and then fix the errors. 
```cpp
TEST(TestSingleParameterConstructorReturnsUTDollarsAsCurrency)
{
	Money money(123.456f);

	CHECK(money.getCurrency() == "TDD");
}
```
* This is another part of TDD, make the test fail the first time, then make it pass. This fails so let's fix it by modifying the original constructor.
```cpp
...
	Money(float amount)
		: amount_(amount)
		, currency_("TDD")
	{
	}
...
```
* This simple change now fixes the issue at hand and the other tests ensures that no unintended side-effects occur.

###Refactoring and Test Fixtures
By now you can see some common code appearing in the unit tests. We can reduce the size of the test units by using test fixtures. Listed below are the 2 refactored unit tests:
```cpp 
struct ConstructorFixture
{
   ConstructorFixture() : _currencyFF( "FF" ),
      _floatNumber123( 12345678.90123f )
   {
   };
 
   const std::string _currencyFF;
   const float _floatNumber123;
};
 
TEST_FIXTURE( ConstructorFixture, TestConstructorNumber )
{
   Money money( _floatNumber123, _currencyFF );
 
   CHECK_CLOSE( _floatNumber123,
                money.getAmount(),
                0.01f );
}
 
TEST_FIXTURE( ConstructorFixture, TestConstructorCurrency )
{
   Money money( _floatNumber123, _currencyFF );
 
   CHECK( money.getCurrency() == _currencyFF );
}
``` 
 
The struct ConstructorFixture is a common class which can be reused by TEST_FIXTUREs by passing the class name as the first parameter to the TEST_FIXTURE.  The TEXT_FIXTUREs can now reuse the member variables declared within the ConstructorFixture...brilliant!  Hilighted is the common code which will be refactored into a struct for use in our TEST_FIXTUREs.  Replace the 2 test cases on the left with the code on the right in your test application and build.
Testing for equality                 
Now we want to check if 2 Money objects are equal.  Let's start by adding a new test then add our methods.  To do this, I’m going to create a new fixture class and a new TEST_FIXTURE:
``` 
MoneyTestApp.cpp
 
…
struct OperatorFixture
{
   OperatorFixture() : _currencyFF( "FF" ),
                       _currencyUSD( "USD" ),
                       _floatNumber12( 12.0f ),
                       _floatNumber123( 123.0f )
   {};
 
   const std::string _currencyFF;
   const std::string _currencyUSD;
   const float _floatNumber12;
   const float _floatNumber123;
};
 
TEST_FIXTURE( OperatorFixture, TestEqual )
{
   Money money12FF( _floatNumber12, _currencyFF );
   Money money123USD( _floatNumber123, _currencyUSD );
 
   CHECK( money12FF == money12FF );
   CHECK( money123USD == money123USD );
}
…
``` 
Build your solution and it will tell you there’s no == operator defined in Money.  Let’s do that now.  Add the following code to your Money.h file:
``` 
Money.h
 
…  
bool operator ==( const Money &other ) const
   {
      return false;  // this will fail
   }
…
``` 
Remember, you want the test to fail the first time; that’s the only way you know that the test written will return a failure.  Build the project and note the error.  Now you can go back and change the guts of the operator function to this and rebuild:
``` 
Money.h
 
…
return m_amount == other.m_amount  &&
   m_currency == other.m_currency;
…
``` 
We’re trying to follow the TDD (red, green & refactor) policy explicitly to ensure accurate passes and failures of our unit tests.  Let’s add another unit test for inequality:
``` 
MoneyTestApp.cpp
 
…
TEST_FIXTURE( OperatorFixture, TestNotEqual )
{
   Money money12FF( _floatNumber12, _currencyFF );
   Money money123FF( _floatNumber123, _currencyFF );
   Money money12USD( _floatNumber12, _currencyUSD );
   Money money123USD( _floatNumber123, _currencyUSD );
 
   CHECK( money12FF != money123FF );
   CHECK( money12FF != money12USD );
   CHECK( money12USD != money123USD );
}
…
``` 
Build and note the failure.  Now add the implementation:
``` 
Money.h
 
…
bool operator !=( const Money &other ) const
{
   return (*this == other); // is going to fail
}
…
``` 
We should receive 3 new errors for the 3 test failures, excellent!  Time to fix and rebuild:
``` 
Money.h
 
…
bool operator !=( const Money &other ) const
{
   return !(*this == other);
}
…
```
Adding Money
Let's add some adding tests to MoneyTestApp. You know the routine...
``` 
MoneyTestApp.cpp
 
…
TEST( TestAdd )
{
   // setup
   Money money12FF( 12, "FF" );
   Money expectedMoney( 135, "FF" );
 
   // process
   Money money( 123, "FF" );
   money += money12FF;
 
   // check
   CHECK_EQUAL( expectedMoney.getAmount(), money.getAmount() );
   CHECK( money.getAmount() == expectedMoney.getAmount() );  // less information
}
…
``` 
Build and note the failures.  While writing that test case, you may ask yourself, “what is the result of adding money objects of different currencies?”  Obviously this is an error and it should be reported by throwing an exception, say IncompatibleMoneyError, when the currencies are not the same.  We will write another test case for this later.  For now let’s get our testAdd case working:
``` 
Money.h
 
…
Money &operator +=( const Money &other )
{
   m_amount = 9876.54321f;  // this will fail
   return *this;
}
…
``` 
Compile and build.  Notice that in the TestAdd test, there’s 2 checks which look the same, but use different functions to test.  This is shows you the difference between the CHECK and the CHECK_EQUAL functions.  The CHECK function gives you a simple failure, whereas the CHECK_EQUAL will give you actual results and expected results in the failure as highlighted below:
``` 
…
Performing Unit Tests...
d:\dev\money\moneytestapp\moneytestapp.cpp(84): error: Failure in TestAdd: Expected 9876.542969 but was 135.000000
d:\dev\money\moneytestapp\moneytestapp.cpp(85): error: Failure in TestAdd: money.getAmount() == expectedMoney.getAmount()
FAILURE: 2 out of 5 tests failed.
Test time: 0.00 seconds.
…
``` 
Time to fix the += operator:
``` 
Money.h
 
…
Money &operator +=( const Money &other )
{
   m_amount += other.m_amount;
   return *this;
}
…
``` 
Let's implement the incompatible money test exception case before we forget about it...  That test case should expect an IncompatibleMoneyError exception to be thrown.  UnitTest++ can test that for us as well, but you need to specify that the test case should expect an exception to be thrown.  To do this, use the CHECK_THROW function which takes an expression (which should throw an exception) and the exception class name that should be thrown:
``` 
MoneyTestApp.cpp
 
…
TEST( TestIncompatibleMoneyError )
{
   // just test throwing an exception
   CHECK_THROW( throw IncompatibleMoneyError(), IncompatibleMoneyError );
}
…
``` 
Compile to see that the IncompatibleMoneyError exception is not yet implemented and add it to the Money class:
``` 
Money.h
 
…
class IncompatibleMoneyError : public std::runtime_error
{
public:
   IncompatibleMoneyError() : runtime_error( "Incompatible moneys" )
   {
   }
};
 
class Money
{
private:
…
``` 
Build your project successfully.  Let’s add another exception test that really tests our exception functionality:
``` 
MoneyTestApp.cpp
 
…
TEST_FIXTURE( OperatorFixture, TestAddThrow )
{
   Money money123FF( _floatNumber123, _currencyFF );
   Money money123USD( _floatNumber123, _currencyUSD );
 
   CHECK_THROW( money123FF += money123USD, IncompatibleMoneyError )
}
…
``` 
Compile:
``` 
Performing Unit Tests...
d:\dev\money\moneytestapp\moneytestapp.cpp(99): error: Failure in TestAddThrow: Expected exception: "IncompatibleMoneyError" not thrown
FAILURE: 1 out of 7 tests failed.
Test time: 0.00 seconds.
``` 
Very nice indeed.  We have not yet added the exception throwing logic to our += operator in our Money class, so no exception was thrown which is an error.  Let’s implement our exception handling in the += operator:
``` 
Money.h
 
…
   Money &operator +=( const Money &other )
   {
      if ( m_currency != other.m_currency )
      {
         throw IncompatibleMoneyError();
      }
 
      m_amount += other.m_amount;
      return *this;
   }
```
 
Build the project and it should now succeed.  For the sake of learning one more test function, we’re going to do a timed, performance test.  This one’s a little trickier; add the following code:
``` 
MoneyTestApp.cpp
 
…
#include "TimeConstraint.h"
#include "TestResults.h"
…
TEST( TimeConstraintAdd )
{
   UnitTest::TestResults result;
   {
      UnitTest::TimeConstraint t( 10, result, "", 0, "" );
 
      Money money12FF( 12, "FF" );
      Money expectedMoney( 135, "FF" );
 
      Money money( 123, "FF" );
      money += money12FF;
 
      UnitTest::TimeHelpers::SleepMs(20);  // artificially force failed test
   }
 
   CHECK_EQUAL( 0, result.GetFailureCount() );
}
…
``` 
The UnitTest::TimeHelpers::SleepMs() function allows you to artificially slow down the test so that it fails.  The first parameter in the UnitTest::TimeConstraint constructor is the milliseconds in which the processing should complete, so I’m adding a 20ms delay so that it fails.  Build and note the following failure: 
``` 
Performing Unit Tests...
d:\dev\money\moneytestapp\moneytestapp.cpp(118): error: Failure in TimeConstraintAdd: Expected 0 but was 1
FAILURE: 1 out of 8 tests failed.
Test time: 0.02 seconds.
Project : error PRJ0019: A tool returned an error code from "Performing Unit Tests..."
``` 
Now you can comment this delay and the test should pass.
 
Files
Visual Studio project files.
Other Links
Listed below are some other helpful links for UnitTest++:
A little history on UnitTest++ from Noel Llopis
UnitTest++ Homepage
Credits
This article was written by Matthew Granic of Medical Simulation Corporation®.  Inspired from many others, especially Noel Llopis and all the TDD newbies around the net (like me) who are looking for 'Hello World' and ‘Money’ examples of UnitTest++ J