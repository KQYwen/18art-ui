<template>
	<view class="">
		<cu-custom bgColor="bg-white" :isBack="false">

			<block slot="content">登录迅软数藏</block>

		</cu-custom>
		<view class="topbak">

		</view>

		<view class="content1">


			<view class="form">
				<view class="flex align-center">

					<view class="font26 padding-left-xs hui">
						手机号码
					</view>
				</view>
				<view class="">
					<input type="tel" v-model="mobile" placeholder="请输入手机号" placeholder-class="placesty" class="inp">
				</view>
				<view class="flex align-center" style="margin-top: 46rpx;">

					<view class="font26 padding-left-xs hui">
						密码
					</view>
				</view>
				<view class="">
					<input type="password" v-model="psd" placeholder="请输入密码" placeholder-class="placesty" class="inp">
				</view>
				<view class="flex align-center justify-center font24 margin-top-sm">
					<view class="flex align-center">
						<radio :checked="radio" color="#3B3F47" style="transform: scale(.5);" @tap="radio=!radio">
						</radio>
						<view class="col-999" @tap="radio=!radio">
							已阅读并同意
						</view>
						<view class="" @click="util.urlTo('../my/agreement?id=2')">
							《用户服务协议》
						</view>
						和
						<view class="" @click="util.urlTo('../my/agreement?id=1')">
							《隐私权益》
						</view>
					</view>
				</view>
				<view style="margin-top: 70rpx;">
					<view class="submit font30" @click="login">
						登录
					</view>
					<view class="flex align-center font24" style="margin-top: 30rpx;">
						<view class="flex-sub text-black" @click="util.urlTo('reg')">
							注册账号
						</view>
						<view class="text-black" @click="util.urlTo('reset')">
							忘记密码?
						</view>
					</view>
				</view>
			</view>
			<!-- 按钮 -->

			<tfgg-verify :shows="sliderVerifyFLag" @result="success" @change="isShowimage"></tfgg-verify>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				sliderVerifyFLag: false,
				radio: false,
				BtnText: '获取验证码',
				second: 60,
				mobile: '',
				psd: '',
				iswugan: false,
				token: ''
			}
		},
		onLoad() {
			if (uni.getStorageSync('token')) {
				uni.reLaunch({
					url: '../home/index'
				})
				return false;
			}
			this.invite_code = this.GetQueryString("invite_code");
			if (this.invite_code) {
				// uni.reLaunch({
				// 	url: 'register?invite_code=' + this.invite_code
				// })
				this.util.urlTo('reg?invite_code=' + this.invite_code);
			} else {
				// if (uni.getStorageSync('token')) {
				// 	uni.reLaunch({
				// 		url: '../index/index'
				// 	})
				// }
			}
		},
		methods: {
			getQueryVariable(variable) {
				var query = window.location.search.substring(1);
				var vars = query.split("&");
				for (var i = 0; i < vars.length; i++) {
					var pair = vars[i].split("=");
					if (pair[0] == variable) {
						return pair[1];
					}
				}
				return (false);
			},
			GetQueryString(name) {
				var reg = new RegExp("(^|&)" + name + "=([^&]*)(&|$)", "i");
				var r = window.location.search.substr(1).match(reg);
				if (r != null) return (decodeURIComponent(r[2]));
				return null;
			},
			success(e) {
				this.util.showToast('验证通过')
				this.token = e;
				this.sliderVerifyFLag = false;
				this.submit()
			},
			login() {
				if (!this.radio) {
					this.util.showToast("请阅读并同意隐私协议");
					return false;
				}
				if (this.util.checkPhone(this.mobile)) {} else {
					this.util.showToast("请输入正确手机号");
					return false;
				}
				if (!this.psd) {
					this.util.showToast("请输入密码");
					return false;
				}
				// this.sliderVerifyFLag = true;
				this.submit();
			},
			submit() {
				this.util.request('user/login', {
					account: this.mobile,
					password: this.psd,
					wg_token: this.token
				}, 'POST').then(res => {
					uni.setStorageSync('info', res.userinfo)
					uni.setStorageSync('token', res.userinfo.token)
					uni.switchTab({
						url: '/pages/home/index'
					})
				})
			},
			isShowimage(e) {
				this.sliderVerifyFLag = e;
				uni.showToast({
					title: '验证失败',
					icon: 'none'
				});
			}
		}
	}
</script>

<style>
	page {
		background-color: #fff;

	}

	.hui {
		font-size: 24rpx;
		font-family: Source Han Sans CN-Regular, Source Han Sans CN;
		font-weight: 400;
		color: #9F9F9F;
	}

	.topbak {
		background: url('@/static/login_bg.png') no-repeat center;
		background-size: 100% 100%;
		height: 350rpx;
		width: 100%;
	}

	.content1 {
		position: relative;
		bottom: 30rpx;
		border-radius: 30rpx 30rpx 0 0;
		background-color: #fff;
		padding: 52rpx 40rpx;
		/* 	width: 100%;
		height:100vh;
		background: url('@/static/zhucebg.png') no-repeat;
		background-size: contain; */
	}

	.item {
		width: 660rpx;
		height: 540rpx;
		border-radius: 30rpx;
		background-color: white;
		margin: 0rpx auto;
		position: relative;
		top: 446rpx;
	}

	.submit {
		margin: 0 auto;
		width: 662rpx;
		height: 100rpx;
		background: #3B3F47;
		border-radius: 6rpx;
		line-height: 100rpx;
		text-align: center;
		color: #fff;
	}

	.title {
		padding: 28rpx 0rpx 14rpx;
	}

	.flex {
		display: flex;
		align-items: center;
	}

	input {
		border: solid 1rpx #999999;
		padding: 22rpx 34rpx;
		border-radius: 12rpx;
	}

	.plsty {
		color: #8A8A8A;
		font-size: 26rpx;
	}

	.mar {
		margin: 0rpx 40rpx;
	}

	.btn {
		color: white;
		font-size: 32rpx;
		line-height: 82rpx;
		height: 82rpx;
		background: linear-gradient(0deg, #1A9EFF 0%, #0FB8FF 100%);
		border-radius: 12rpx;
	}

	.yzm {
		font-size: 26rpx;
		color: #1198EA;
		border: solid 1rpx #1198EA;
		width: 192rpx;
		padding: 27rpx 0rpx;
		text-align: center;
		border-radius: 12rpx;
	}

	.form {}

	.placesty {
		font-size: 26rpx;
		color: #AAAAAA;
	}

	.inp {

		border: none;
		border-bottom: 1rpx solid #F5F5F5;

		height: 82rpx;
		margin-top: 19rpx;
	}
</style>
