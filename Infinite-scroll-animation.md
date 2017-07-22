 override func collectionView(_ collectionView: UICollectionView, cellForItemAt indexPath: IndexPath) -> UICollectionViewCell {
        
        
        let cell = collectionView.dequeueReusableCell(withReuseIdentifier: categoryCellid, for: indexPath) as! UICollectionViewCell.callProductObject4Cell = callCategoryObject[indexPath.item]
        
        
        var finalCellFrame = cell.frame
        //check the scrolling direction to verify from which side of the screen the cell should come.
        var translation = collectionView.panGestureRecognizer.translation(in: collectionView.superview!)
        if translation.x > 0 {
            cell.frame = CGRect(x: finalCellFrame.origin.x - 1000, y: -500.0, width: 0, height: 0)
        }
        else {
            cell.frame = CGRect(x: finalCellFrame.origin.x + 1000, y: -500.0, width: 0, height: 0)
        }
        UIView.animate(withDuration: 0.5, animations: {() -> Void in
            cell.frame = finalCellFrame
        })
        
        return cell
    }