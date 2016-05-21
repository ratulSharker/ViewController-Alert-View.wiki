## Usage

***

Usage of the ViewControllerAlertView (link to the repository) is pretty straight forward. There are two level of usage described following.

1. Preliminary Usage.
2. Under the hood.

### 1. Preliminary Usage:
This preliminary usage will walk through the standard procedure, about how to simply make a YourCustomAlert using ViewControllerAlertView. For sake of simplicity lets think you have the following directory structure

<pre>
--Project directory
  |--ViewControllerAlertView (group)
  |  |-ViewControllerAlertView.h
  |  |-ViewControllerAlertView.m
  |
  |--YourCustomAlertView (group)
  |
  |--Other project related groups and files...
</pre>

**Step 1:** now create a storyboard file into the `YourCustomAlertView` group, name it `cAlert` now the project directory structure may look like following

<pre>
--Project directory
  |--ViewControllerAlertView (group)
  |  |-ViewControllerAlertView.h
  |  |-ViewControllerAlertView.m
  |
  |--YourCustomAlertView (group)
  |  |-cAlert.storyboard
  |
  |--Other project related groups and files...
</pre>

**Step 2:** now create a objective-c class file named as `CustomAlert`, which extends the ViewControllerAlertView(link to the ViewControllerAlertView directory) class as a base class. It will create two file named **CustomAlert.h** and **CustomAlert.m**. 

CustomAlert.h should look like following:
<pre>
//
// paste the code for CustomAlert.h
//
</pre>

CustomAlert.m should look like following:
<pre>
//
// paste the code for CustomAlert.m
//
</pre>

after adding this two file into your project group structure, it should look like following

<pre>
--Project directory
  |--ViewControllerAlertView (group)
  |  |-ViewControllerAlertView.h
  |  |-ViewControllerAlertView.m
  |
  |--YourCustomAlertView (group)
  |  |-cAlert.storyboard
  |  |-CustomAlert.h
  |  |-CustomAlert.m
  |  
  |--Other project related groups and files...
</pre>

**Step 3:** open the cAlert.storyboard and add a UIViewController(appledoc reference) into it.

<pre>
--
-- gif screenshot of adding the viewController in storyboard
--
</pre>

Now set `CustomAlert` class the custom class of the newly added UIViewController.

<pre>
--
-- gif screenshot of setting CustomAlert class as the Custom class of the ViewControllerAlertView
--
</pre>

Make the added UIViewController as the initial ViewController. This is very critical step, it's necessity is discussed briefly in **Under the hood** (link the section here) section.

<pre>
--
-- gif screenshot of making the ViewController the initial viewController
--
</pre>

**Step 4:** now customize the ViewController according to your need. Whatever component needed to complete your requirement add into the ViewController. Take their `IBOutlet` or `IBaction` and plug their logic inside the `CusomAlert.h` and `CustomAlert.m` according to your need.

**Step 5:** now it's time to instantiate the `CustomAlert` to be shown into the proper event. Use the class method `+(void)makeAnAlert:(NSString *)storyboardName` implemented in the ViewControllerAlertView (link to the viewControllerAlertView directory). Following code snippet shows the exact code.

```obj-c
    CustomAlert *customAlert = (CustomAlert*) [CustomAlert makeAnAlert:@"cAlert"];
```

Look closely, here the storyboard name is passed as the argument. It's going to return a reference to an object of ViewControllerAlertView type, which can be type cast to the `CustomAlert` reference. Thus the `CustomAlert` is properly initiated.

The basic code to present the `CustomAlert` is to use the following code portion

```obj-c
    [customAlert showOn:self WithAnimation:SHOW_WITH_FADE_IN];
```

Given code portion will show up the `customAlert` on top of the current UIViewController (appledoc reference) implementation. By means of "Current UIViewController" implementation it means that it could be following things

* an extended version of the UIViewController (appledoc reference)
* an UINavigationController (appledoc reference)
* an UITabbarController (appledoc reference)
* an UITableviewController (appledoc reference)
* and many more...

In the animation param, a simple fade in (wiki link) animation is requested to be performed. For more details have a look inside the under the hood (link to the under the hood).

To hide out similarly, there is less hassle to think of. Use the following code portion

```obj-c
    [customAlert hideWithAnimation:HIDE_WITH_FADE_OUT onComplete:nil];
```

Obviously, same as showing, there are many more things can be done in hiding also, for that take a look inside the under the hood (link to the under the hood).

**NB:** These are the basics of using the ViewControllerAlertView (link to the repository directory). There are many more option out there. Have a details look in to the under the hood (link to the under the hood section) for more details.

