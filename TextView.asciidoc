textView and textField are similar almost, but textView is for multiple lines and textField is for single line
    
let textview = UITextView()

    textview.frame = CGRect(x: 10, y: 100, width: self.view.frame.size.width - 20, height: 100)
    textview.layer.borderWidth = 2
    textview.layer.borderColor = UIColor.green.cgColor
     self.view.addSubview(textview)

     // textview.isEditable = false