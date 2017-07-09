import UIKit

class CustomTabBarController: UITabBarController {
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        
        
       
        let homeVCNavController = UINavigationController(rootViewController: HomeCVC(collectionViewLayout: UICollectionViewFlowLayout()))
        homeVCNavController.tabBarItem.title = "Home"
        homeVCNavController.tabBarItem.image = UIImage(named: "logo")?.withRenderingMode(.alwaysOriginal)
        
        
//        let transportLayout = UICollectionViewFlowLayout()
//        let transportCVC = UICollectionViewController(collectionViewLayout: transportLayout)
        let transportVC = Transport()
        transportVC.navigationItem.title = "Transport"
        
        let transportNavController = UINavigationController(rootViewController: transportVC)
        transportNavController.tabBarItem.title = " Transport "
        transportNavController.tabBarItem.image = UIImage(named: "logo")?.withRenderingMode(.alwaysOriginal)
        
        
        let emergencyCallController = EmergencyCallTVC()
        emergencyCallController.navigationItem.title = "Emergency Call"
        
        let emergencyNavController = UINavigationController(rootViewController: emergencyCallController)
        emergencyNavController.tabBarItem.title = "Emergency Call"
        emergencyNavController.tabBarItem.image = UIImage(named: "logo")?.withRenderingMode(.alwaysOriginal)
       
       
       
        
        let map = Map()
        map.navigationItem.title = "Map"
        let mapNavController = UINavigationController(rootViewController: map)
        
        mapNavController.tabBarItem.title = "Map"
        mapNavController.tabBarItem.image = UIImage(named: "logo")?.withRenderingMode(.alwaysOriginal)

        let hotelGuestHouseVC = HotelGuestHouse()
        hotelGuestHouseVC.navigationItem.title = "Hotel & Guest House"
        let hotelGuestHouseNavController = UINavigationController(rootViewController: hotelGuestHouseVC)
        
       hotelGuestHouseNavController.tabBarItem.title = "  Hotel & Guest House  "
        hotelGuestHouseNavController.tabBarItem.image = UIImage(named: "hotel")?.withRenderingMode(.alwaysOriginal)
        
        
        
        
        viewControllers = [homeVCNavController,emergencyNavController,transportNavController,hotelGuestHouseNavController,mapNavController]
        
        tabBar.isTranslucent = false
        
        let topBorder = CALayer() // tabBar borderLine
        topBorder.frame = CGRect(x: 0,y: 0, width: 1000, height: 0.5)
        topBorder.backgroundColor = UIColor.red.cgColor
        
        tabBar.layer.addSublayer(topBorder)
        tabBar.clipsToBounds = true
        
        
        
        
    }
}