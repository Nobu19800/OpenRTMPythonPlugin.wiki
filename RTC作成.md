<!--
# 目次
* [コード生成](#コード生成)
* [ソースコード編集](#ソースコード編集)
-->

このページではシミュレータ上のアクチュエータ、センサなどの入出力を行うRTCの開発手順を説明します。

※Chreonoid付属のPythonスクリプトのような形式で書くのが本来のやり方だと思いますが、Windows 32bit環境で一部ソースコードのコンパイルが失敗するため独自の関数を定義してあります。


## コード生成
通常のRTCの開発手順と同じ手順で、RTC BuilderによりPythonのコードを生成してください。
特に通常のRTC開発の手順と違う点は無いため省略します。


## ソースコード編集

生成したソースコードにRTCのモジュール名のクラス(TankIoならばclass TankIo)が記述されているので、そのクラスに以下の関数を追加してください。

|関数名|引数|説明|
|---|---|---|
|setBody|body, ControlLinkObj|Bodyオブジェクトを設定する関数(必須)<br>ControlLinkObjは関節の入出力などを行う関数を定義したモジュール|
|inputFromSimulator||センサの計測値などをアウトポートから出力する処理等を記述する関数(任意)<br>シミュレーションステップ後に実行される|
|inputFromSimulator||アクチュエータのトルクなどをインポートから入力する処理等を記述する関数(任意)<br>シミュレーションステップ前に実行される|


具体的には以下のようになります。

<pre>
class TankIo(OpenRTM_aist.DataFlowComponentBase):
	##
	# @brief constructor
	# @param manager Maneger Object
	# 
	def __init__(self, manager):

	(省略)

	def setBody(self, body, ControlLinkObj):
		self.ioBody = body
		self.ControlLink = ControlLinkObj
		self.cannonY = self.ControlLink.getLink(self.ioBody, "CANNON_Y")
		self.cannonP = self.ControlLink.getLink(self.ioBody, "CANNON_P")
		self.crawlerL = self.ControlLink.getLink(self.ioBody, "CRAWLER_TRACK_L")
		self.crawlerR = self.ControlLink.getLink(self.ioBody, "CRAWLER_TRACK_R")

		self.light = self.ControlLink.getLight(self.ioBody, "MainLight")

	def inputFromSimulator(self):
		if self.ioBody:
			self._d_angles.pan = self.ControlLink.getJointPosition(self.cannonY)
			self._d_angles.tilt = self.ControlLink.getJointPosition(self.cannonP)
			
			OpenRTM_aist.setTimestamp(self._d_angles)
			self._anglesOut.write()

	def outputToSimulator(self):
		wheel_radius = 0.05
		wheel_distance = 0.2
		if self.ioBody:
			if self._torquesIn.isNew():
				data = self._torquesIn.read()
				self.ControlLink.setJointForce(self.cannonY, data.data[0])
				self.ControlLink.setJointForce(self.cannonP, data.data[1])
			if self._velocitiesIn.isNew():
				data = self._velocitiesIn.read()
				vx = data.data.vx
				va = data.data.va
				
				rms = (vx + va*wheel_distance)/wheel_radius
				lms = (vx - va*wheel_distance)/wheel_radius
				
				self.ControlLink.setJointVelocity(self.crawlerL, lms)
				self.ControlLink.setJointVelocity(self.crawlerR, rms)
			if self._lightSwitchIn.isNew():
				data = self._lightSwitchIn.read()
				
				self.ControlLink.lightOn(self.light, data.data[0])

	(省略)


</pre>

まず、setBody関数内で制御対象のLinkオブジェクト、Lightオブジェクトを取得しています。

getLink関数でLinkオブジェクト、getLight関数でLightオブジェクトを取得できます。
引数にはLinkの名称を入力してください。

<pre>
	def setBody(self, body, ControlLinkObj):
		self.ioBody = body
		self.ControlLink = ControlLinkObj
		self.cannonY = self.ControlLink.getLink(self.ioBody, "CANNON_Y")

		(省略)

		self.light = self.ControlLink.getLight(self.ioBody, "MainLight")
</pre>


関節に力、もしくはトルクを入力する場合はsetJointForce関数を使います。

位置、角度の場合はsetJointPosition関数、速度、角速度の場合はsetJointVelocity関数を使用します。

<pre>
self.ControlLink.setJointForce(self.cannonY, torque)
</pre>


関節の位置、、もしくは角度を取得す場合はgetJointPosition関数を使用します。
速度、角速度の場合はgetJointVelocity関数、力、トルクの場合はgetJointForce関数を使用します。

<pre>
torque = self.ControlLink.getJointPosition(self.cannonY)
</pre>

ライトのオンオフを設定する場合はlightOn関数を使います。

<pre>
self.ControlLink.lightOn(self.light, True)
</pre>


各関数を実装したら、[動作確認](動作確認)の手順でアイテムの追加、Pythonファイルの設定を行うとRTCが起動します。