

import UIKit

class MyCollectionViewController: UICollectionViewController, UICollectionViewDelegateFlowLayout {
    
    let myCellid = "mycellid"
    var myArray = ["myItem 1", "myItem 2", "myItem 3"]

    override func viewDidLoad() {
        super.viewDidLoad()
        
        navigationItem.title = "My collectionView"
        
        collectionView?.backgroundColor = .white
        
    
        
        collectionView?.register(MyCell.self, forCellWithReuseIdentifier: myCellid)
       
        
        navigationItem.rightBarButtonItem = UIBarButtonItem(title: "Insert", style: .plain, target: self, action: #selector(MyCollectionViewController.insert))
        

    }
    

    
    func insert() {
        myArray.append("ItemText \(myArray.count + 1)")
        
        let insertionIndexPath = IndexPath(row: myArray.count - 1, section: 0)
        
     
        
        collectionView?.insertItems(at: [insertionIndexPath])
    }
    
    override func collectionView(_ collectionView: UICollectionView, numberOfItemsInSection section: Int) -> Int {
        return myArray.count
    }
    
    override func collectionView(_ collectionView: UICollectionView, cellForItemAt indexPath: IndexPath) -> UICollectionViewCell {
        let myCell = collectionView.dequeueReusableCell(withReuseIdentifier: myCellid, for: indexPath) as! MyCell
        myCell.nameLabel.text = myArray[indexPath.item]
        myCell.myCollectionViewController = self
        return myCell
    }
    
    func collectionView(_ collectionView: UICollectionView, layout collectionViewLayout: UICollectionViewLayout, sizeForItemAt indexPath: IndexPath) -> CGSize {
        return CGSize(width: view.frame.width, height: 100)
    }
   

    
    func deleteCell(_ cell: UICollectionViewCell) {
        if let deletionIndexPath = collectionView?.indexPath(for: cell) {
            myArray.remove(at: deletionIndexPath.item)
          
            
            collectionView?.deleteItems(at: [deletionIndexPath])
        }
    }

}



class MyCell: UICollectionViewCell {
    
    var myCollectionViewController: MyCollectionViewController?
    


    
    override init(frame: CGRect) {
        super.init(frame: frame)
        
         setupViews()
    }
    required init?(coder aDecoder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }
    
    let nameLabel: UILabel = {
        let label = UILabel()
        label.text = "Sample Item"
        label.translatesAutoresizingMaskIntoConstraints = false
        label.font = UIFont.boldSystemFont(ofSize: 14)
        return label
    }()
    
    let actionButton: UIButton = {
        let button = UIButton(type: .system)
        button.setTitle("Delete", for: UIControlState())
        button.translatesAutoresizingMaskIntoConstraints = false
        return button
    }()
    
    func setupViews() {
        addSubview(nameLabel)
        addSubview(actionButton)
        
        actionButton.addTarget(self, action: #selector(MyCell.handleAction), for: .touchUpInside)
        
        addConstraints(NSLayoutConstraint.constraints(withVisualFormat: "H:|-16-[v0]-8-[v1(80)]-8-|", options: NSLayoutFormatOptions(), metrics: nil, views: ["v0": nameLabel, "v1": actionButton]))
        
        addConstraints(NSLayoutConstraint.constraints(withVisualFormat: "V:|[v0]|", options: NSLayoutFormatOptions(), metrics: nil, views: ["v0": nameLabel]))
        addConstraints(NSLayoutConstraint.constraints(withVisualFormat: "V:|[v0]|", options: NSLayoutFormatOptions(), metrics: nil, views: ["v0": actionButton]))

    }
    
    func handleAction() {
        
        
        myCollectionViewController?.deleteCell(self)
    }
    
}

