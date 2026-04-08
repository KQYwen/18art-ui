<template>
	<view class="">
		<cu-custom bgColor="bg-color" :isBack="true" style="color: #444;">
			<block slot="backText"></block>
			<block slot="content">我的钱包</block>
			<block slot="right">
				<view class="padding-right-sm col-999" @click="util.urlTo('detailed')">
					余额明细
				</view>
			</block>
		</cu-custom>
		<view class="" style="padding:44rpx;">
			<view class="bg text-white" style="padding: 0 42rpx;">
				<view class="font32" style="text-align: left;padding-top: 76rpx;color: #fff;font-weight:300;">
					钱包余额(元）
				</view>
				<view class="" style="font-size: 40rpx;text-align: left;margin-top:24rpx;color: #fff;font-weight: bold;">
					{{info.money}}
				</view>
				
				
				<view class="flex align-center " style="margin-top: 60rpx;flex-direction: row-reverse;">
					
					<view @click="tixian" class="btn text-lu bg-white flex align-center justify-center margin-left-lg">
						提现
					</view>
					<view @click="torecharge" class="btn text-lu bg-white flex align-center justify-center">
						充值
					</view>
					
				</view>
			</view>
		</view>
		<!-- <view class="btnbggg"  @click="util.urlTo('bank_list')" style="position:fixed;left:44rpx;bottom:50rpx;">绑定银行卡</view> -->
	</view>
</template>

<script>
	export default {
		data() {
			return {
				info: {}
			}
		},
		onShow(e) {
			this.getinfo();
		},
		methods: {
			getinfo(){
				this.util.getUserInfo().then(res => {
					this.info = res;
				})
			},
			torecharge(){
				this.util.urlTo('recharge')
				// this.util.showToast('通道维护')
			},
			tixian(){
				if(this.info.real == 1){
					this.util.urlTo('withdrawal')
				}else{
					this.util.showMsg('您还未实名认证,请前往实名', 2000,this.util.urlTo('../index/shiming'));
				}
			}
		}
	}
</script>

<style>
	.bg{
		background: url('@/static/money_bg.png') no-repeat center;
		height: 354rpx;
		
		background-size: 100% 100%;
	}
	.btn{
		width: 176rpx;
		height: 60rpx;
		background: #fffff;
		box-shadow: 0px 2rpx 10rpx 0px rgba(0,0,0,0.15000000596046448);
		border-radius: 262rpx;
		text-align: center;
		line-height:60rpx;
		/* color: #fff; */
	}
</style>