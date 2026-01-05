<template>
	<view class="wrap">			
		 <swiper class="banner" autoplay indicator-dots interval="3000" circular>
		     <swiper-item v-for="picture in pictures" :key="picture.id">
		         <image :src="picture.url" class="dev-titleimage"></image>
		    </swiper-item>
		</swiper>
		<view class="dev-bigtitle">守护健康 你我同行</view>
		
		<view class="dev-area">
			<view class="dev-cart">
				<view class="">
					<view class="dev-name">频率</view>
					<image class="dev-logo" src="../../static/frequency.png" mode=""></image>
				</view>
				<view class="dev-data">{{temp}} Hz</view>
			</view>
			<view class="dev-cart">
				<view class="">
					<view class="dev-name">幅度</view>
					<image class="dev-logo" src="../../static/magnitude.png" mode=""></image>
				</view>
				<view class="dev-data">{{humi}} V</view>
			</view>
			<view class="dev-cart">
				<view class="">
					<view class="dev-name">灯</view>
					<image class="dev-logo" src="../../static/lamp.png" mode=""></image>
				</view>
				<switch :checked="led" @change="onLedSwitch" color="#2b9939"/>
			</view>

		</view>
	</view>

</template>

<script>
	const {
		createCommonToken
	} = require('@/key.js')
	export default {
		data() {
			return {
				temp: '',
				humi: '',
				led: true,
				token: '',
				pictures:[
					{id:'1',url:"../../static/slipper/1.png"},
					{id:'2',url:"../../static/slipper/2.png"},
					{id:'3',url:"../../static/slipper/3.png"},
					{id:'4',url:"../../static/slipper/4.png"},
					{id:'5',url:"../../static/slipper/5.png"},
				],
			}
		},
		onLoad() {
			const params = {
				author_key: 'OPNHF2Px21wnaCKUZqQbyhM9FqPGjnhzRtaGoEAz7O0HESjh5k5TK6FxBggQ25eU',
				version: '2022-05-01',
				user_id: '420749',
			}
			this.token = createCommonToken(params);
		},
		onShow() {
			this.fetchDevData();
			setInterval(()=>{
				this.fetchDevData();
			},1000)										//每1s上传一次数据
		},
		methods: {
			fetchDevData() {
				uni.request({
					url: 'https://iot-api.heclouds.com/thingmodel/query-device-property', //仅为示例，并非真实接口地址。
					method: 'GET',
					data: {
						product_id: '8f9EO1312w',						//自己的产品ID
						device_name: 'd1'						//自己的设备名称
					},
					header: {
						'authorization': this.token //自定义请求头信息
					},
					success: (res) => {
						console.log(res.data);
						this.temp = res.data.data[2].value;
						this.humi = res.data.data[0].value;
						this.led = res.data.data[1].value === 'true';

					}
				});
			},
			onLedSwitch(event) {
				console.log(event.detail.value);
				let value = event.detail.value;
				uni.request({
					url: 'https://iot-api.heclouds.com/thingmodel/set-device-property', //仅为示例，并非真实接口地址。
					method: 'POST',
					data: {
						product_id: '8f9EO1312w',								//自己的产品ID
						device_name: 'd1',							//自己的设备名称
						params: {
							"led": value
						}
					},
					header: {
						'authorization': this.token //自定义请求头信息
					},
					success: () => {
						console.log('LED ' + (value ? 'ON' : 'OFF') + ' !');
					}
				});
			}

		},
		
	}
</script>

<style>
	.wrap {
		padding: 30rpx;
	}

	.dev-area {
		display: flex;
		justify-content: space-between;
		flex-wrap: wrap;
	}

	.dev-cart {
		/* height: 150rpx;
		width: 320rpx; */
		height:20%;
		width:95%;
		border-radius: 30rpx;
		margin-top: 30rpx;
		display: flex;
		justify-content: space-around;		
		align-items: center;
		box-shadow: 0 0 30rpx #ccc;
		margin-left: auto; /* 左外边距自动 */
		margin-right: auto; /* 右外边距自动 */
	}

	.dev-name {
		font-size: 20rpx;
		text-align: center;
		color: #6d6d6d;
	}

	.dev-logo {
		width: 70rpx;
		height: 70rpx;
		margin-top: 10rpx;
	}

	.dev-data {
		font-size: 50rpx;
		color: #6d6d6d;
	}
	
	.dev-bigtitle{
		font-size: 50rpx;
		text-align: center;
		color: #6d6d6d;
	}
	
	.dev-firsttitle{
		font-size: 40rpx;
		color: #55007f;
	}
	
	.dev-titleimage{
		width: 200rpx;
		height: 200rpx;
		margin-top: 10rpx;
		justify-content: center;
	}
	.dev-cart2 {
		height: 300rpx;
		width: 650rpx;
		border-radius: 50rpx;
		margin-top: 30rpx;
		margin-left: auto; /* 左外边距自动 */
		margin-right: auto; /* 右外边距自动 */
		display: flex;
		justify-content: center;		
		align-items: center;
	}
	.banner,
	.banner image{
	    width: 100%;
	    height: 750rpx; /* 根据图片高度调整 */
	}

</style>