
import UIKit

@UIApplicationMain
class AppDelegate: UIResponder, UIApplicationDelegate {

  var window: UIWindow?


  func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {
    
    
   window = UIWindow(frame: UIScreen.main.bounds)
    window?.makeKeyAndVisible()
    
   
    window?.rootViewController = UINavigationController(rootViewController: MainViewController())
    
    // add "View controller-based status bar appearance" in "Info.plist" as "NO" value
    application.statusBarStyle = .lightContent
    
    return true
  }

}




import UIKit
    class MainViewController: UIViewController {
      
     
      
      override func viewDidLoad() {
        super.viewDidLoad()
        
      //  i am trying to add UIWebView programmatically in swift. but it's not working. please help me
        
        let webview = UIWebView()
        
        webview.frame = CGRect(x: 20, y: 240, width: 280, height: 310)
        
        let url = NSURL(string: "http://azmalonline.blogspot.com/")
        
        let request = NSURLRequest(url: url as! URL)
        
        webview.scalesPageToFit = true
        
        webview.loadRequest(request as URLRequest)
        
        self.view.addSubview(webview)
      
}
}
