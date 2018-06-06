      let alertView = UIAlertController(title: "SELECT METHOD", message: "What would you like to do?", preferredStyle: .alert)
        alertView.addAction(UIAlertAction(title: "Login", style: .default, handler: { (alertAction) -> Void in
         //   logUserIn1()
        }))
        alertView.addAction(UIAlertAction(title: "Login 2", style: .default, handler: { (alertAction) -> Void in
            //   logUserIn2()
        }))
        alertView.addAction(UIAlertAction(title: "Login 3", style: .default, handler: { (alertAction) -> Void in
            //   logUserIn3()
        }))
        alertView.addAction(UIAlertAction(title: "Cancel", style: .cancel, handler: nil))
        present(alertView, animated: true, completion: nil)