
import UIKit

class ViewController: UITabBarController, UITabBarControllerDelegate {
  
  override func viewDidLoad() {
    super.viewDidLoad()
    
    //Assign self for delegate for that ViewController can respond to UITabBarControllerDelegate methods

    self.delegate = self
    
  }
  
  override func viewWillAppear(_ animated: Bool) {
    super.viewWillAppear(animated)
    
    // Create for Tab one
    let tabOne = TabOneViewController()
    let tabOneBarItem = UITabBarItem(title: "Tab 1", image: UIImage(named: "defaultImage.png"), selectedImage: UIImage(named: "selectedImage.png"))
    
    tabOne.tabBarItem = tabOneBarItem
    
    
    // Create for Tab two
    let tabTwo = TabTwoViewController()
    let tabTwoBarItem2 = UITabBarItem(title: "Tab 2", image: UIImage(named: "defaultImage2.png"), selectedImage: UIImage(named: "selectedImage2.png"))
    
    tabTwo.tabBarItem = tabTwoBarItem2
    
    self.viewControllers = [tabOne, tabTwo]
    
    
    // Create for Tab three
    let tabThree = TabThreeViewController()
    let tabTwoBarItem3 = UITabBarItem(title: "Tab 3", image: UIImage(named: "defaultImage2.png"), selectedImage: UIImage(named: "selectedImage2.png"))
    
    tabTwo.tabBarItem = tabTwoBarItem3
    
    self.viewControllers = [tabOne, tabTwo, tabThree]
  }
  
  // UITabBarControllerDelegate method
  func tabBarController(_ tabBarController: UITabBarController, didSelect viewController: UIViewController) {
    print("Selected \(viewController.title!)")
  }
  }


class TabOneViewController: UIViewController {
  override func viewDidLoad() {
    super.viewDidLoad()

    // Do any additional setup after loading the view.
    self.view.backgroundColor = UIColor.blue
    self.title = "Tab 1 Blue"
  }
  }



class TabTwoViewController: UIViewController {
  override func viewDidLoad() {
    super.viewDidLoad()
    
    // Do any additional setup after loading the view.
    self.view.backgroundColor = UIColor.red
    self.title = "Tab 2 Red"
  }
  }


class TabThreeViewController: UIViewController {
  override func viewDidLoad() {
    super.viewDidLoad()
    
    // Do any additional setup after loading the view.
    self.view.backgroundColor = UIColor.green
    self.title = "Tab 3 Green"
  }
}
