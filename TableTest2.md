```
//
//  ViewController.swift
//  TableTest2
//
//  Created by Hiroaki Fukuda on 2017/08/18.
//  Copyright © 2017 Hiroaki Fukuda. All rights reserved.
//

import UIKit

class ViewController: UIViewController, UITableViewDataSource {
    
    let statusBarHeight = UIApplication.shared.statusBarFrame.height
    var tableView: UITableView?
    var itemCount:Int = 0
    
    var items = [String]()
    
    func increment() {
        itemCount += 1
        items.append("item\(itemCount)")
    }
    
    func addItem(_ sender:UIButton) {
        print("Hello")
        increment()
        tableView?.reloadData()
        
        if let tb = self.tableView {
            let nos = tb.numberOfSections
            let nor = tb.numberOfRows(inSection: nos-1)
            print("nos = \(nos)")
            print("nor = \(nor)")
            let lastIndex:IndexPath = IndexPath(row: nor-1, section: nos-1)
            
//            tb.scrollToRow(at: lastIndex, at: .bottom, animated: true)
            
            DispatchQueue.main.asyncAfter(deadline: .now() + .milliseconds(200)) {
                if nor > 0 {
                    tb.scrollToRow(at: lastIndex, at: .bottom, animated: true)
                }
            }
        }
    }

    override func viewDidLoad() {
        super.viewDidLoad()
        // Do any additional setup after loading the view, typically from a nib.
        
        tableView = UITableView()
        let frame = CGRect(x: 0, y: statusBarHeight, width: self.view.frame.width,
                           height: self.view.frame.height - statusBarHeight - 50)
        
        tableView?.frame = frame
        tableView?.dataSource = self
        
        if let tb = self.tableView {
            tb.backgroundColor = UIColor.lightGray
            tb.separatorColor = UIColor.clear
            self.view.addSubview(tb)
        }
        
        // Create Button
        let addButton = UIButton()
        addButton.frame = CGRect(x: self.view.frame.width / 2, y: self.view.frame.height - 50, width: 100, height: 50)
        addButton.setTitle("Add", for: .normal)
        addButton.setTitleColor(UIColor.black, for: UIControlState.normal)
        addButton.addTarget(self, action: #selector(ViewController.addItem(_:)), for: UIControlEvents.touchUpInside)
        
        self.view.addSubview(addButton)
        
        
        for _ in 1..<10 {
            increment()
        }
    }

    override func didReceiveMemoryWarning() {
        super.didReceiveMemoryWarning()
        // Dispose of any resources that can be recreated.
    }
    
    public func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        return items.count
    }
    
    public func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        let cell = UITableViewCell(style: .default, reuseIdentifier: "cell")
        cell.backgroundColor = UIColor.clear
        cell.textLabel?.textAlignment = .left // 右揃えにするなら .right
        cell.textLabel?.text = items[indexPath.row]
        self.tableView?.scrollToRow(at: indexPath, at: .bottom, animated: true)
        return cell
    }
}


```