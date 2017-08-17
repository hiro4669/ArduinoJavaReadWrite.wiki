Welcome to the ArduinoJavaReadWrite wiki

```
import UIKit

class ViewController: UIViewController, UITableViewDataSource {
    
    let statusBarHeight = UIApplication.shared.statusBarFrame.height
    var tableView: UITableView?
    var itemCount:Int = 0
    
    var items = [String]()
    
    func addItem(_ sender:UIButton) {
        print("Hello")
        increment()
        tableView?.reloadData()
        
        
        if let tb = self.tableView {
            let ch = tb.contentSize.height
            let fh = tb.frame.size.height
            print("content height = \(ch)")
            print("frame   height = \(fh)")
            let cgp = CGPoint(x: 0, y: (ch-fh))
            tb.setContentOffset(cgp, animated: true)
            
        }
        
        
//        print("contentSize = \(String(describing: self.tableView?.contentSize.height))")
//        print("frameSize    = \(String(describing: self.tableView?.frame.size.height))")
    }
    
    func increment() {
        itemCount += 1
        items.append("item\(itemCount)")
        print("count = \(itemCount)")
    }

    override func viewDidLoad() {
        super.viewDidLoad()
        // Do any additional setup after loading the view, typically from a nib.
        
        tableView = UITableView()
//        let frame = CGRect(x: 0, y: 0, width: self.view.frame.width, height: self.view.frame.height - statusBarHeight)
        let frame = CGRect(x: 0, y: statusBarHeight, width: self.view.frame.width, height: self.view.frame.height - statusBarHeight - 50)
        tableView?.frame = frame
        tableView?.dataSource = self

        if let tb = self.tableView {
            tb.backgroundColor = UIColor.lightGray
            tb.separatorColor = UIColor.clear
            self.view.addSubview(tb)
        }
//        self.view.addSubview(tableView)
        
        // Create Button
        let addButton = UIButton()
        addButton.frame = CGRect(x: self.view.frame.width / 2, y: self.view.frame.height - 50, width: 100, height: 50)
        addButton.setTitle("Add", for: .normal)
        addButton.setTitleColor(UIColor.black, for: UIControlState.normal)
        
        addButton.addTarget(self, action: #selector(ViewController.addItem(_:)), for: UIControlEvents.touchUpInside)
        
        self.view.addSubview(addButton)
        
//        increment()
//        increment()
//        increment()
        
        for _ in 1..<20 {
            increment()
        }
        
        
    }

    override func didReceiveMemoryWarning() {
        super.didReceiveMemoryWarning()
        // Dispose of any resources that can be recreated.
    }
    
    public func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        return items.count
//        return 15
    }
    
    
    public func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let cell = UITableViewCell(style: .value1, reuseIdentifier: "cell")
        cell.backgroundColor = UIColor.clear
        cell.textLabel?.textAlignment = .right
        cell.textLabel?.text = items[indexPath.row]

//        print("scroll")
        self.tableView?.scrollToRow(at: indexPath, at: .bottom, animated: true)
//        self.tableView?.setContent
        
        return cell
    }



}


```