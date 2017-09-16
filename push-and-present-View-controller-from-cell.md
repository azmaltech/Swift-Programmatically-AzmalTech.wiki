// push view
   let navigationController = UINavigationController(rootViewController: ViewController())
        
        window?.addSubview(navigationController.view)


// present view
self.window?.rootViewController?.present(UIViewController(), animated: true, completion: nil)