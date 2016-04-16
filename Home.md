
 */
package stack2;

/**
 *
 * @author Summra
 */
public class Stack2 {
    int []stk=new int[10];
    int top;
 //construtor
  public Stack2(){
     this.top=-1;
      }
  //method
 boolean isEmpy(){
    return (this.top==-1);
       }
boolean isFull(){
     return (this.top==10-1);
          }
 void push(int num){
     if(isFull()==true)
         System.out.println("stack is full");
     else{
         //this.top=this.top+1;
         this.stk[++top]=num;
     }
         
 }
   public int pop(){
      
int num = 0;
if(isEmpy()==true)
{
    System.out.print("Stack Empty");
}
else
{
    num=this.stk[this.top];
    this.top=this.top-1;
    System.out.println("pop num is:="+num);

}
return num;
}
    void disply(){
        System.out.println("stack element after pop");
     if(this.top==-1)
         System.out.println("stack is empty");
     else
         for(int i=this.top;i>=0;i--)
             System.out.println(+stk[i]);
         }
    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) {
        Stack2 obj=new Stack2();
            obj.push(5);
            obj.push(6);
            obj.push(4);
            obj.disply();
            obj.pop();
            obj.disply();
    }
        // TODO code application logic here
}