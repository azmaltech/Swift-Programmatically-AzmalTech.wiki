      let alertView = UIAlertController(title: "You need to log in first", message: "To access the special features of the app you need to log in first.", preferredStyle: .alert)
        alertView.addAction(UIAlertAction(title: "Login", style: .default, handler: { (alertAction) -> Void in
         //   logUserIn()
        }))
        alertView.addAction(UIAlertAction(title: "Cancel", style: .cancel, handler: nil))
        present(alertView, animated: true, completion: nil)