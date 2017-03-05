// AppDelegate.swift Modifier

import UIKit

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {
  
  var window: UIWindow?
  
  
  func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
    
    
    window = UIWindow(frame: UIScreen.main.bounds)
    
    window?.makeKeyAndVisible()
   
    
    let controller = ViewController()
    
    
  
    let navigationController = UINavigationController(rootViewController: controller)
    
    window?.rootViewController = navigationController
    
    // Navigation color
    UINavigationBar.appearance().barTintColor = UIColor.darkGray
    
    // Navigation TitleText color
    UINavigationBar.appearance().titleTextAttributes = [NSForegroundColorAttributeName: UIColor.white]
     
 
    
    // for apps own bars color
    application.statusBarStyle = .lightContent
    
   
    
    
    // TabBar code begin from here 
    
    let vc1 = UIViewController()
    vc1.view.backgroundColor = UIColor.orange
    vc1.tabBarItem.title = "Orange"
    vc1.tabBarItem.image = UIImage(named: "heart")
    
    // Set up the second View Controller
    let vc2 = UIViewController()
    vc2.view.backgroundColor = UIColor.purple
    vc2.tabBarItem.title = "Purple"
    vc2.tabBarItem.image = UIImage(named: "star")
    
    let vc3 = UIViewController()
    vc3.view.backgroundColor = UIColor.green
    vc3.tabBarItem.title = "Green"
    vc3.tabBarItem.image = UIImage(named: "star")
    
    // Set up the Tab Bar Controller to have three tabs
    let tabBarController = UITabBarController()
    tabBarController.viewControllers = [vc1, vc2, vc3]
    
    // Make the Tab Bar Controller the root view controller
    window?.rootViewController = tabBarController
    window?.makeKeyAndVisible()
    
    return true
    
  }
  
}
