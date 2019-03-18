### CGTransform3d example:

This creates a rotated perspective:

```swift
let rect:CGRect = {
	let size:CGSize = .init(width:200,height:200)
	let pos:CGPoint = {
		let screenCenter:CGPoint = .init(x:UIScreen.main.bounds.width/2,y:UIScreen.main.bounds.height/2)
		return .init(x:screenCenter.x - size.width/2, y:screenCenter.y - size.height/2)
	}()
	return .init(origin:pos,size:size)
}()
let graphicView:UIView = .init(frame:rect)
graphicView.backgroundColor = .blue

let graphicView2:UIView = .init(frame:rect)
graphicView2.backgroundColor = UIColor.red.withAlphaComponent(0.3)
view.addSubview(graphicView2)

let graphicView3:UIView = .init(frame:rect)
graphicView3.backgroundColor = UIColor.green.withAlphaComponent(0.3)
view.addSubview(graphicView3)

var transform:CATransform3D = CATransform3DIdentity
transform.m34 = 1.0 / -200
let yRotation:CGFloat = CGFloat(Double.pi / 6)
let xRotation:CGFloat = CGFloat(Double.pi / -5)
let zRotation:CGFloat = CGFloat(Double.pi / 8)
transform = CATransform3DRotate(transform,yRotation , xRotation, zRotation, 0.0)

let newTransform = CATransform3DTranslate(transform, 0, 0, -200)
let newNewTransform = CATransform3DTranslate(transform, 0, 0, -100)

graphicView.layer.transform = newTransform
graphicView2.layer.transform = newNewTransform
graphicView3.layer.transform = transform

view.addSubview(graphicView)
```