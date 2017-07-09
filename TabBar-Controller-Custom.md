

import Foundation
import UIKit

class CustomTabBarController: UITabBarController {
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        
        let layout = UICollectionViewFlowLayout()
            let homeProductCollectionView = HomeProductCollectionView(collectionViewLayout: layout)
        homeProductCollectionView.navigationItem.title = "Product Category"
        
        let homeNavController = UINavigationController(rootViewController: homeProductCollectionView)
        
        homeNavController.tabBarItem.title = " Product Category"
        homeNavController.tabBarItem.image = UIImage(named: "product_icon")?.withRenderingMode(.alwaysOriginal)
        
        
        
        //        let serviceLayout = UICollectionViewFlowLayout()
        //        let serviceCollectionViewCon = UICollectionViewController(collectionViewLayout: transportLayout)
        let serviceController = ServiceViewController()
        serviceController.navigationItem.title = "Service"
        
        let serviceNavController = UINavigationController(rootViewController: serviceController)
        serviceNavController.tabBarItem.title = " Service "
        serviceNavController.tabBarItem.image = UIImage(named: "service_icon")?.withRenderingMode(.alwaysOriginal)
        
        
        let dealController = DealViewController()
        dealController.navigationItem.title = "Deals"
        
        let dealNavController = UINavigationController(rootViewController: dealController)
        dealNavController.tabBarItem.title = "Deals"
        dealNavController.tabBarItem.image = UIImage(named: "deal_icon")?.withRenderingMode(.alwaysOriginal)
        
        
        
        
        let storeController = StoreViewController()
        storeController.navigationItem.title = "Store"
        let storeNavController = UINavigationController(rootViewController: storeController)
        
        storeNavController.tabBarItem.title = "Store"
        storeNavController.tabBarItem.image = UIImage(named: "store_icon")?.withRenderingMode(.alwaysOriginal)
        
        let MeController = MeViewController()
        MeController.navigationItem.title = "Me"
        let MeNavController = UINavigationController(rootViewController: MeController)
        
        MeNavController.tabBarItem.title = "Me"
        MeNavController.tabBarItem.image = UIImage(named: "user_icon")?.withRenderingMode(.alwaysOriginal)
        
        
        
        
        viewControllers = [homeNavController,dealNavController,serviceNavController,MeNavController,storeNavController]
        
        tabBar.isTranslucent = false
        
        let topBorder = CALayer() // tabBar borderLine
        topBorder.frame = CGRect(x: 0,y: 0, width: 1000, height: 0.5)
        topBorder.backgroundColor = UIColor.red.cgColor
        
        tabBar.layer.addSublayer(topBorder)
        tabBar.clipsToBounds = true
        
        
        
        
    }
}
