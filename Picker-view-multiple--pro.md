
class ViewController: UIViewController, UIPickerViewDelegate, UIPickerViewDataSource, UITextFieldDelegate {

    @IBOutlet weak var textbox1: UITextField!
    @IBOutlet weak var textbox2: UITextField!
    
    @IBOutlet weak var dropdown1: UIPickerView!
    
    @IBOutlet weak var dropdown2: UIPickerView!
    
    
    var age = ["10-20","20-30","30-40"]
    var Gender = ["Male","Female"]

    func numberOfComponents(in pickerView: UIPickerView) -> Int {
        return 1
    }
    func pickerView(_ pickerView: UIPickerView, numberOfRowsInComponent component: Int) -> Int {
        var countrows : Int = age.count
        if pickerView == dropdown2 {
        
        countrows = self.Gender.count
        }
        
        return countrows
    }

    func pickerView(_ pickerView: UIPickerView, titleForRow row: Int, forComponent component: Int) -> String? {
        if pickerView == dropdown1 {
        
        let titleRow = age[row]

            return titleRow
            
        }

        else if pickerView == dropdown2{
            let titleRow = Gender[row]
            
            return titleRow
        }
        
        return ""
    }
    
    
    
    func pickerView(_ pickerView: UIPickerView, didSelectRow row: Int, inComponent component: Int) {
        if pickerView == dropdown1 {
            self.textbox1.text = self.age[row]
            self.dropdown1.isHidden = true
        }
        
        else if pickerView == dropdown2{
            self.textbox2.text = self.Gender[row]
            self.dropdown2.isHidden = true

        }
    }
    
    
    func textFieldDidBeginEditing(_ textField: UITextField) {
        if (textField == self.textbox1){
        self.dropdown1.isHidden = false
        
        }
        else if (textField == self.textbox2){
            self.dropdown2.isHidden = false
            
        }
        
    }

    override func viewDidLoad() {
        super.viewDidLoad()
        // Do any additional setup after loading the view, typically from a nib.
    }

    override func didReceiveMemoryWarning() {
        super.didReceiveMemoryWarning()
        // Dispose of any resources that can be recreated.
    }


}

