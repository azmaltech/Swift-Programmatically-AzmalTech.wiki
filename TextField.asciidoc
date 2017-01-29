 func addTextField(){
    let myTextField = UITextField()
 myTextField.frame = CGRect(x: 100, y: 50, width: view.frame.width - 200, height: 40)
    // myTextField.frame = CGRect(x: 30, y: 30, width: 200, height: 30)
    myTextField.backgroundColor = UIColor.white
   myTextField.textAlignment = .center
  myTextField.borderStyle = UITextBorderStyle.roundedRect
//myTextField.borderStyle = UITextBorderStyle.Line
myTextField.placeholder = "Enter text here"
myTextField.font = UIFont.systemFontOfSize(15)
myTextField.borderStyle = UITextBorderStyle.RoundedRect
myTextField.autocorrectionType = UITextAutocorrectionType.No
myTextField.keyboardType = UIKeyboardType.Default
myTextField.returnKeyType = UIReturnKeyType.Done
myTextField.clearButtonMode = UITextFieldViewMode.WhileEditing;
// myTextField.contentVerticalAlignment = UIControlContentVerticalAlignment.Center
myTextField.delegate = self

    self.view.addSubview(myTextField)

/*
// Delegate Methods:

    // MARK:- ---> Textfield Delegates
    func textFieldDidBeginEditing(textField: UITextField) {
        print("TextField did begin editing method called")
    }

    func textFieldDidEndEditing(textField: UITextField) {
        print("TextField did end editing method called")
    }

    func textFieldShouldBeginEditing(textField: UITextField) -> Bool {
        print("TextField should begin editing method called")
        return true;
    }

    func textFieldShouldClear(textField: UITextField) -> Bool {
        print("TextField should clear method called")
        return true;
    }

    func textFieldShouldEndEditing(textField: UITextField) -> Bool {
        print("TextField should snd editing method called")
        return true;
    }

    func textField(textField: UITextField, shouldChangeCharactersInRange range: NSRange, replacementString string: String) -> Bool {
        print("While entering the characters this method gets called")
        return true;
    }

    func textFieldShouldReturn(textField: UITextField) -> Bool {
        print("TextField should return method called")
        textField.resignFirstResponder();
        return true;
    }
    // MARK: Textfield Delegates <---
*/
     }