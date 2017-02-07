*** some problem have

import UIKit

class ViewController: UIViewController {
 
  override func viewDidLoad() {
    super.viewDidLoad()
    
    setupTextField()
    setupButton()
  }

  func setupTextField() {
    
    let textField = UITextField()
    textField.placeholder = "text here"
    textField.textAlignment = .center
    textField.layer.borderWidth = 2
    textField.layer.cornerRadius = 1
    textField.layer.borderColor = UIColor.gray.cgColor
    
    self.view.addSubview(textField)
    
    textField.translatesAutoresizingMaskIntoConstraints = false
    
    // left or leading
    // here multiplier is as leading space
    let leftConstraint = NSLayoutConstraint(item: textField, attribute: .leftMargin, relatedBy: .equal, toItem: view, attribute: .leftMargin, multiplier: 1.0, constant: 0)
    
    // here multiplier is as top space
    let topConstraint = NSLayoutConstraint(item: textField, attribute: .top, relatedBy: .equal, toItem: topLayoutGuide, attribute: .bottom, multiplier: 5.0, constant: 0)
    
    // here multiplier is width - size
    let rightConstrain = NSLayoutConstraint(item: textField, attribute: .rightMargin, relatedBy: .equal, toItem: view, attribute: .rightMargin, multiplier: 1.0, constant: 0)
    
    view.addConstraints([leftConstraint, topConstraint, rightConstrain])
  
  }
  
  func setupButton() {
    
    let button = UIButton()
    button.frame = CGRect(x: 0, y: 0, width: 100, height: 80)
    button.setTitle("Enter3", for: .normal)
    button.setTitleColor(UIColor.yellow, for: .normal)
    button.backgroundColor = UIColor.green
    self.view.addSubview(button)
    
    // auto constraints
    button.translatesAutoresizingMaskIntoConstraints = false
    
    
    // left or leading
    // here multiplier as leading space
    let leftConstraint = NSLayoutConstraint(item: button, attribute: .leftMargin, relatedBy: .equal, toItem: view, attribute: .leftMargin, multiplier: 2.0, constant: 0)
    
    let topConstraint = NSLayoutConstraint(item: button, attribute: .top, relatedBy: .equal, toItem: topLayoutGuide, attribute: .bottom, multiplier: 10.0, constant: 0)
    
    let rightConstrain = NSLayoutConstraint(item: button, attribute: .rightMargin, relatedBy: .equal, toItem: view, attribute: .rightMargin, multiplier: 0.80, constant: 0)
    
    view.addConstraints([leftConstraint, topConstraint, rightConstrain])
  }
  
}
