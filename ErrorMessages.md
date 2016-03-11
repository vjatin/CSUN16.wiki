//
//  ViewController.swift
//  test
//
//  Created by Jatin K Vaishnav on 03/21/16.
//  Copyright © 2015 Jatin K Vaishnav. All rights reserved.
//

import UIKit

class ViewController: UIViewController {

    @IBOutlet weak var userid: UITextField!
    @IBOutlet weak var required: UILabel!
    @IBOutlet weak var requiredpwd: UILabel!
    @IBOutlet weak var pwd: UITextField!
    @IBAction func login(sender: AnyObject) {
        
        if (userid.text == "")
        {
            self.required.hidden = false
            self.userid.accessibilityLabel = "User ID required"
            UIAccessibilityPostNotification(UIAccessibilityLayoutChangedNotification, userid)
            return
        }
        
        if (pwd.text == "")
        {
            self.requiredpwd.hidden = false
            self.pwd.accessibilityLabel = "Password required"
            UIAccessibilityPostNotification(UIAccessibilityLayoutChangedNotification, pwd)
        }
    }
    
    override func viewDidLoad() {
        super.viewDidLoad()
        // Do any additional setup after loading the view, typically from a nib.
        self.required.hidden = true
        self.requiredpwd.hidden = true
    }

    override func didReceiveMemoryWarning() {
        super.didReceiveMemoryWarning()
        // Dispose of any resources that can be recreated.
    }

}