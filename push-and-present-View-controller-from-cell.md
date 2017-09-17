// push view
   let navigationController = UINavigationController(rootViewController: ViewController())
        
        window?.addSubview(navigationController.view)


// present view
self.window?.rootViewController?.present(UIViewController(), animated: true, completion: nil)


    let layout = UICollectionViewFlowLayout()
        let control = CartCollectionView(collectionViewLayout: layout)
        let navigationController = UINavigationController(rootViewController: control)
        
        window?.addSubview(navigationController.view)
      
        
         //self.window?.rootViewController?.present(UIViewController(), animated: true, completion: nil)


   if indexPath.item == 0 {
            
            let navigationCon: UINavigationController? = (UIApplication.shared.keyWindow?.rootViewController as? UINavigationController)
            
            let layout = UICollectionViewFlowLayout()
            let control = CategoryCollectionView(collectionViewLayout: layout)
            navigationCon?.pushViewController(control, animated: true)