import UIKit
class SampleViewController: UITableViewController {
    var secondButton: UIButton!


    override func viewDidLoad() {
        super.viewDidLoad()
        constraint = NSLayoutConstraint(item: secondButton, attribute: .bottom, relatedBy: .equal, toItem: self.view, attribute: .bottom, multiplier: 1.0, constant: -40.0)
        self.view.addConstraint(constraint)
        constraint = NSLayoutConstraint(item: secondButton, attribute: .centerX, relatedBy: .equal, toItem: self.view, attribute: .centerX, multiplier: 1.0, constant: 0.0)
        self.view.addConstraint(constraint)
        constraint = NSLayoutConstraint(item: secondButton, attribute: .width, relatedBy: .equal, toItem: nil, attribute: NSLayoutAttributeNotAnAttribute, multiplier: 1.0, constant: 200.0)
        self.view.addConstraint(constraint)
    }

    override func didReceiveMemoryWarning() {