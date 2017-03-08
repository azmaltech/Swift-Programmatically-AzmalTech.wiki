// TabBar 0 F
import UIKit

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {

  var window: UIWindow?


  func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
    
    
    self.window = UIWindow(frame: UIScreen.main.bounds)
    
    // write subclass customName instant of UIViewController()
    let firstVC = UIViewController()
    firstVC.view.backgroundColor = UIColor.orange
    firstVC.tabBarItem.title = "Orange"
    firstVC.tabBarItem.image = UIImage(named: "imageNameA.png")
    let nav1 = UINavigationController()
    nav1.viewControllers = [firstVC]
    
    let secondVC = UIViewController()
    secondVC.tabBarItem.title = "Yellow"
    secondVC.tabBarItem.image = UIImage(named: "imageNameB")
    let nav2 = UINavigationController()
    nav2.viewControllers = [secondVC]
    
    let thirdVC = UIViewController()
    thirdVC.view.backgroundColor = UIColor.green
    thirdVC.tabBarItem.title = "Green"
    thirdVC.tabBarItem.image = UIImage(named: "imageNameA")
    let nav3 = UINavigationController()
    nav3.viewControllers = [thirdVC]
    
    let tabs = UITabBarController()
    tabs.viewControllers = [nav1, nav2, nav3]
    
    self.window!.rootViewController = tabs;
    self.window?.makeKeyAndVisible();
    
    return true
  }

}

