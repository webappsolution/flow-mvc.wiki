[Back to Wiki Home](https://github.com/WebAppSolutionInc/flow-mvc/wiki)

# Jasmine

We've chose [Jasmine](http://pivotal.github.com/jasmine) for a unit testing framework. Jasmine is a behavior driven development (BDD) framework. It does not depend on any other JavaScript frameworks. It does not require a DOM. And it has a clean, obvious syntax so that you can easily write tests. It allows your tests to be run in a lot of other environments - Rails, PHP, Node.js, Palm webOS, and even iPhone (say PhoneGap).

For developers familiar with JUnit, FlexUnit, or unit testing frameworks for other languages, Jasmine is a fairly trivial framework to understand. 

Where in Flex we had:

```flex
package applicationTest._suites_
{
    import applicationTest.AppTest;
     
    [Suite]
    [RunWith("org.flexunit.runners.Suite")] 
    public class AppTestSuite {
         
        public var appTest:AppTest;
  
    }
}
```

We have even simpler syntax in a file called AppTestSuite.js:

```
describe("App Test Suite", function() {
   ...
});
```

In Flex we'd now create separate classes to be added to the suite and add the test functions using the [Test] annotation:

```js
   public class AppTest {
         
        public function AppTest() { }
         
        [Test]
        public function trueIsTrue():void{
            
            Assert.assertTrue(true);
           
        }
    }
```

In Jasmine we have Specs in place of [Test] annotated functions. Specs are defined by calling the global Jasmine function _it_, which, like _describe_ takes a string and a function. The string is a title for this _spec_ and the function is the _spec_, or test. A _spec_ contains one or more expectations that test the state of the code under test.

```js
describe("App Test Suite", function() {
    it("true Is True", function() {
        expect(true).toBe(true);
    });
});
```

In Flex Unit, you could create variables and control the scope and lifetime of them:

```js
   public class AppTest {
         
        public var app:App;
         
        public function AppTest() { }

        [Before]
        public function setUp():void {
            this.app = new App(); 
        }
         
        [After]
        public function tearDown():void {
            this.app = null; 
        }
         
        [Test]
        public function appHasBeenCreated():void{
            Assert.assertTrue(this.app != null);
        }
    }
```

Well you can do the same thing in Jasmine and it even looks the same:

```js
describe("App Test Suite", function() {

    var app = null;

    // just like [Before]
    beforeEach(function() {
         app = Ext.create("MyApp");
    }

    // just like [after]
    afterEach(function() {
         app = null;
    }

    it("app Has Been Created", function() {
        expect(app).toBe(!null);
    });
});
```

# Setup

Jasmine testing gets it scaffolding from HTML file, spec_runner.html in the CafeTownsend test/unit-test/extjs/app directory. This file is analogous to the scaffolding built by FlexUnit. The following example shows the loading of the dependencies and the loading of the actual tests:

```js
<head>
    <title>ExtJS Unit Test: Sample App Jasmine Tests</title>

    <!-- Jasmine -->
    <script type="text/javascript" src="../../../lib/jasmine-1.3.1/jasmine.js"></script>
    <script type="text/javascript" src="../../../lib/jasmine-1.3.1/jasmine-html.js"></script>
    <link href="../../../lib/jasmine-1.3.1/jasmine.css" type="text/css" rel="stylesheet" />

    <!-- ExtJS -->
    <script type="text/javascript" charset="utf-8" src="../../../lib/ext-4.1.1a/ext-dev.js"></script>

    <!-- Project specific requirements -->
    <script type="text/javascript" src="../../../lib/log4javascript-1.4.5/log4javascript.js"></script>
    <!--<script type="text/javascript" src="../../../lib/deft-0.8.8/deft-debug.js"></script>-->
    <script type="text/javascript" src="app/app-loader.js"></script>

    <!-- Classes to be tested / dependencies -->
    <script type="text/javascript" src="../../../app/MyApp.js"></script>

    <!-- UNIT TEST CLASSES -->
    <script type="text/javascript" src="app/AppTestSuite.js"></script>

</head>
```

The code within the body kicks things off on page load. See the [Jasmine docs](http://pivotal.github.com/jasmine) for all of the various configurations, filters, and report types Jasmine supports:

```js
<body>

    <div id="test"></div>

    <script type="text/javascript">
        var jasmineEnv = jasmine.getEnv();
        var trivialReporter = new jasmine.TrivialReporter();

        jasmineEnv.updateInterval = 1000;

        jasmineEnv.addReporter(trivialReporter);

        jasmineEnv.specFilter = function(spec) {
            return trivialReporter.specFilter(spec);
        };

        jasmineEnv.execute();
    </script>

</body>
```