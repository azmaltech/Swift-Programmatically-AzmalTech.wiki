

import UIKit

class ViewControllerMain: UIViewController {

  override func viewDidLoad() {
    super.viewDidLoad()
   self.view.backgroundColor = UIColor.darkGray
    lableSetUp()
    textFieldSetUp()
    buttonSetUp()
    
    
  }
  func  lableSetUp(){
    
 let label = UILabel()
  
    label.frame = CGRect(x: 100, y: 50, width: 150, height: 40)
    label.text = "hello world"
    label.textColor = UIColor.green
    label.layer.borderWidth = 1
    label.layer.cornerRadius = 5
    label.layer.borderColor = UIColor.green.cgColor
    label.textAlignment = .center
    label.font = UIFont.boldSystemFont(ofSize: 20)
    self.view.addSubview(label)
    
  }
 
  func textFieldSetUp(){
    let textField = UITextField()
    textField.frame = CGRect(x: 100, y: 100, width: 150, height: 40)
    textField.placeholder = "text here"
    textField.layer.borderWidth = 1
    textField.layer.cornerRadius = 5
    textField.layer.borderColor = UIColor.green.cgColor
    textField.textAlignment = .center
    textField.font = UIFont.systemFont(ofSize: 20)
    textField.textColor = UIColor.green
    self.view.addSubview(textField)
  }

  func buttonSetUp(){
    let button = UIButton()
    button.frame = CGRect(x: 100, y: 150, width: 150, height: 40)
    button.setTitle("Enter", for: .normal)
    button.setTitleColor(UIColor.green, for: .normal)
    button.addTarget(self, action: #selector(self.buttonTarget), for: .touchUpInside)
    
    self.view.addSubview(button)
  }

  func buttonTarget(){
    // i like to get textField text  here
    label.text = textField.text
    
    
    
  }
}

