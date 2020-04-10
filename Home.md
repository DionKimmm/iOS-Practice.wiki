1. 옵셔널 체이닝을 이용하여 sender버튼의 타이틀 부분을 추출하는 코드를 한줄로 표현하시오:
<pre><code>    
override func prepare(for segue: UIStoryboardSegue, sender: Any?) {
    if segue.identifier == Storyboard.ShowImageSegue {
        if let ivc = (segue.destination as? ImageViewController)  {

->            if let sendingButton = sender as? UIButton {
->               let imageName = sendingButton.currentTitle
->            }

        }
    }
}
</code></pre>
.

2. seguement로 페이지를 전환하는 경우, 그 페이지에서 뒤로가기를 누르면 힙 메모리로부터 영구적으로 삭제된다. 이는 반복되는 페이지를 이용할 때 매번 새롭게 페이지를 불러오게 되는데, Target-Action 으로 페이지를 전환하게 되면 페이지 재사용이 가능하다. (@IBAction)