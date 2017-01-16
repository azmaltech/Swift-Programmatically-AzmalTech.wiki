// AppDelegate.swift modifier
import UIKit

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {
  
  var window: UIWindow?
  
  
  func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
    
    
    window = UIWindow(frame: UIScreen.mainScreen().bounds)
    
    
    window?.makeKeyAndVisible()
    
    let controller = ViewController()
    
    let navigationController = UINavigationController(rootViewController: controller)
    
    window?.rootViewController = navigationController
    
    // Navigation color
    UINavigationBar.appearance().barTintColor = UIColor.orange
    
    // Navigation TitleText color
    UINavigationBar.appearance().titleTextAttributes = [NSForegroundColorAttributeName: UIColor.white]
    
    // for apps own bars color
    application.statusBarStyle = .lightContent
    
    // Override point for customization after application launch.
    return true
  }
  }

// ViewController.swift modifier

import UIKit


class ViewController: UIViewController {
  // Remove "Main" text in Main interface of Deployment Info
  
  override func viewDidLoad() {
    super.viewDidLoad()
    
    
    self.view.backgroundColor = UIColor.red
  }
  
}