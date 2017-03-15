UIBezierPath画图。画一个带三角的view通过UIBezierPath画出一个带圆角的有箭头的view使用方法
使用

let view = LZPArrowView(frame: frame) 
view.direction = .top 
view.spaceTriWidth = 14 
view.spaceTriHeight = 6 
view.color = UIColor.red
view.spaceRadio = 10 
view.offSet = 40 
view.beginDraw()