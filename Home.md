1. 옵셔널 체이닝을 이용하여 sender버튼의 타이틀 부분을 추출하는 코드를 한줄로 표현하시오:
<pre><code>    
override func prepare(for segue: UIStoryboardSegue, sender: Any?) {
        if segue.identifier == Storyboard.ShowImageSegue {
            if let ivc = (segue.destination as? ImageViewController)  {
                if let sendingButton = sender as? UIButton {
                    let imageName = sendingButton.currentTitle
                }
            }
        }
    }
</code></pre>
.