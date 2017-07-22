   override func scrollViewDidScroll(_ scrollView_: UIScrollView) {
        let currentOffsetX: CGFloat = scrollView_.contentOffset.x
        let currentOffSetY: CGFloat = scrollView_.contentOffset.y
        let contentHeight: CGFloat = scrollView_.contentSize.height
        if currentOffSetY < (contentHeight / 8.0) {
            scrollView_.contentOffset = CGPoint(x: currentOffsetX, y: (currentOffSetY + (contentHeight / 2)))
        }
        if currentOffSetY > ((contentHeight * 6) / 8.0) {
            scrollView_.contentOffset = CGPoint(x: currentOffsetX, y: (currentOffSetY - (contentHeight / 2)))
        }
    }
