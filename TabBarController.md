

import UIKit

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {
  
  var window: UIWindow?
  
  
  func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {

    window = UIWindow(frame: UIScreen.main.bounds)
    window?.makeKeyAndVisible()
    
    window?.rootViewController = CustomTabBarController()
    UINavigationBar.appearance().barTintColor = UIColor(red: 51/255, green: 90/255, blue: 149/255, alpha: 1)
    UINavigationBar.appearance().titleTextAttributes = [NSForegroundColorAttributeName: UIColor.yellow]
   
    UITabBar.appearance().tintColor = UIColor.brown
  //  UITabBar.appearance().titleTextAttributes = [NSForegroundColorAttributeName: UIColor.white()]
    
  
     // select "Info.plist" in "project Navigator" add "View controller-based status bar appearance". Next select "Value" to "NO"  
    application.statusBarStyle = .lightContent
    
    
    return true
  }
  
}



import UIKit

class CustomTabBarController: UITabBarController{
  override func viewDidLoad() {
    super.viewDidLoad()
    
    let controller = ViewController()
    controller.navigationItem.title = "WhiteNC"
    let navigationController = UINavigationController(rootViewController: controller)
    
    navigationController.title = "WhiteTB"
    navigationController.tabBarItem.image = UIImage(named: "tylogo")
    

    
    let greenController = GreenViewController()
    greenController.navigationItem.title = "GreenNC"
    let greenNavigationController = UINavigationController(rootViewController: greenController)
    
    greenNavigationController.tabBarItem.title = "GreenTB"
    greenNavigationController.tabBarItem.image = UIImage(named: "tylogo")
    
  
    let darkgrayController = DarkGrayViewController()
    darkgrayController.navigationItem.title = "DarkGrayNC"
    let darkgrayNavigationController = UINavigationController(rootViewController: darkgrayController)
    darkgrayNavigationController.tabBarItem.title = "DarkGrayTB"
    darkgrayNavigationController.tabBarItem.image = UIImage(named: "tylogo")
    
   
    viewControllers = [navigationController,greenNavigationController,darkgrayNavigationController]
    
    tabBar.isTranslucent = false
    
    let topBorder = CALayer() // tabBar borderLine
    topBorder.frame = CGRect(x: 0,y: 0, width: 1000, height: 0.5)
    topBorder.backgroundColor = UIColor.red.cgColor
    
    tabBar.layer.addSublayer(topBorder)
    tabBar.clipsToBounds = true
    
  }
}



import UIKit


class ViewController: UIViewController{

  override func viewDidLoad() {
    super.viewDidLoad()
    
   self.view.backgroundColor = UIColor.white
   
  }
}



import UIKit
class GreenViewController : UIViewController{
  
  override func viewDidLoad() {
    super.viewDidLoad()
    self.view.backgroundColor = UIColor.green
  }
}



import UIKit

class DarkGrayViewController: UIViewController{
  
  override func viewDidLoad() {
    super.viewDidLoad()
    
    self.view.backgroundColor = UIColor.darkGray
  }
}