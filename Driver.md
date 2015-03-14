## Driver specifications (Work in progress)
### Interface to Comedi
### Interface to the Simulator
### Interface to the calling function
The driver will be called from main() in the elevator control executable (Whatever that should be called). First time as an initialisation like this:
    func main() {  
        if driver.Init() == 1 {  
            fmt.Println("Driver intialized")  
        }  
    ...  
    }
