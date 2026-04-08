<template>
	<view class="">
		<cu-custom bgColor="bg-white" :isBack="true">
			<block slot="content">
				{{info.name}}的空间
			</block>
		</cu-custom>
		<view class="page">

			<view class="top">
				<image :src="info.background_img" mode=""></image>
			</view>
			<view class="info">
				<view class="info_img">
					<image :src="info.avatar" mode=""></image>
				</view>
				<view class="name">{{info.name}}</view>
				<view class="text">{{info.introduce}}</view>
				<view class="num justify-center">
					<view class=""> <text class="cu">{{info.follow_num}}</text>粉丝 </view>
					<view class="" style="margin-left:100rpx;"> <text class="cu">{{info.zan_num}}</text>获赞 </view>
				</view>
				<view class="right flex align-center justify-center" @click="guanzhu" v-if="is_follow==0">
					<image src="/static/guanzhu.png" mode=""></image>
					关注
				</view>
				<view class="right right2 flex align-center justify-center" @click="guanzhu" v-if="is_follow==1">
					<image src="/static/guanzhu2.png" mode=""></image>
					已关注
				</view>
			</view>

			<view class="jieshao">
				<view class="title flex align-center justify-center">
					<image src="/static/title_xian.png" mode="" style="margin-right:10rpx;"></image>
					介绍
					<image src="/static/title_xian.png" mode="" style="margin-left:10rpx;"></image>
				</view>
				<view class="text">
					<rich-text :nodes="info.personal_introduce"></rich-text>
				</view>

			</view>

			<view class="cangpin">
				<view class="title flex align-center justify-center">
					<image src="/static/title_xian.png" mode="" style="margin-right:10rpx;"></image>
					藏品馆
					<image src="/static/title_xian.png" mode="" style="margin-left:10rpx;"></image>
				</view>
				<view class="big" v-for="(item,index) in list" :key="index"
					@click="util.urlTo('/pages/home/info?id='+item.id)">

					<image :src="item.goods_image" mode="widthFix" class="img"></image>
					<view class="num1 flex align-center justify-center" @click.stop="dianzan(item.id,item.is_zan)">
						<u-icon name="heart" color="#9F9F9F" size="28" style="margin-right:15rpx;"
							v-if="item.is_zan==0"></u-icon>
						<u-icon name="heart" color="#E64039" size="28" style="margin-right:15rpx;"
							v-if="item.is_zan==1"></u-icon>
						{{item.zan_num}}
					</view>

					<view class="information ">
						<view class="information_title">{{item.goods_name}}</view>
						<view class="flex align-center left_box" style="font-size:18rpx;margin: 14rpx  14rpx 0 0;">
							<view class="left flex justify-center align-center text-white">
								发行量
							</view>
							<view class="right flex justify-center align-center">
								{{item.limit_number}}份
							</view>
						</view>
						<view class="flex align-center flex-between u-margin-top-10">

							<view class="font36" style="color: #444444;font-weight: 600;">
								<span>￥</span>{{item.goods_price}}
							</view>
						</view>
					</view>
				</view>
			</view>
		</view>
	</view>
</template>

<script>
	export default {
		data() {
			return {
				id: 0,
				info: null,
				list: [],
				last_page: 1,
				page: 1,
				is_follow: 0

			}
		},
		methods: {
			getinit() {
				this.util.request('ip_manager/detail', {
					id: this.id
				}).then(res => {
					this.info = res.info
					this.is_follow = res.is_follow
				})
			},
			getlist() {
				this.util.request('ip_manager/goods', {
					id: this.id,
					page: this.page
				}).then(res => {
					this.last_page = res.last_page
					this.list = this.list.concat(res.data)
				})
			},
			guanzhu() {
				this.util.request('ip_manager/follow', {
					id: this.id
				}).then(res => {
					this.getinit()
					if (this.is_follow == 0) {
						uni.showToast({
							icon: 'none',
							title: '关注成功'
						})
					} else {
						uni.showToast({
							icon: 'none',
							title: '成功取消关注'
						})
					}
				})
			},
			dianzan(id, type) {
				this.util.request('ip_manager/zan', {
					goods: id
				}).then(res => {
					this.list = []
					this.page = 1
					this.getinit()
					this.getlist()
					if (type == 0) {
						uni.showToast({
							icon: 'none',
							title: '点赞成功'
						})
					} else {
						uni.showToast({
							icon: 'none',
							title: '成功取消点赞'
						})
					}
				})
			}
		},
		onReachBottom() {
			if (this.page < this.last_page) {
				this.page += 1
				this.getlist()
			}
		},
		onLoad(e) {
			this.id = e.id
			this.getinit()
			this.getlist()
		}
	}
</script>

<style lang="scss">
	.page {
		padding-bottom: 50rpx;
		margin-top: -78rpx;


		.top {
			width: 100%;
			height: 300rpx;

			image {
				width: 100%;
				height: 300rpx;

			}
		}

		.info {
			position: relative;
			bottom: 74rpx;
			text-align: center;

			.info_img {
				display: flex;
				justify-content: center;

				image {
					width: 150rpx;
					height: 150rpx;
					box-shadow: 0px 8px 20rpx 0px rgba(0, 0, 0, 0.10000000149011612);
					border-radius: 100%;
				}

			}

			.name {
				margin-top: 44rpx;
				font-size: 28rpx;
				font-family: PingFang SC-中黑体, PingFang SC;
				font-weight: 500;
				color: #444444;
			}

			.text {
				font-size: 24rpx;
				font-family: PingFang SC-常规体, PingFang SC;
				font-weight: normal;
				color: #9F9F9F;
				margin-top: 30rpx;
			}

			.num {
				margin-top: 30rpx;
				color: #9F9F9F;
				font-size: 24rpx;
				display: flex;
				align-items: center;

				.cu {
					color: #444444;
					font-weight: 500;
				}
			}

			.right {
				width: 190rpx;
				height: 68rpx;
				background: linear-gradient(315deg, #1E2127 0%, #3B3F47 100%);
				border-radius: 120rpx;
				font-size: 28rpx;
				font-family: PingFang SC-中黑体, PingFang SC;
				font-weight: 500;
				color: #FFFFFF;
				margin: 44rpx auto;

				image {
					width: 32rpx;
					height: 32rpx;
					margin-right: 10rpx;
				}
			}

			.right2 {
				background: #B9B9B9;
			}
		}

		.cangpin {
			width: 700rpx;
			min-height: 448rpx;
			// padding: 44rpx 30rpx;
			box-sizing: border-box;
			margin: 40rpx auto;

			.title {
				font-size: 28rpx;
				font-family: zcool-gdh-Medium, zcool-gdh;
				font-weight: 500;
				color: #3B3F47;

				image {
					width: 20rpx;
					height: 4rpx;

				}
			}

			.big {
				width: 100%;
				margin-top: 30rpx;
				background: #FFFFFF;
				box-shadow: 0px 20rpx 24rpx 0px rgba(0, 0, 0, 0.0313725508749485);
				padding: 20rpx;
				border-radius: 20rpx;
				position: relative;

				.left {
					background: #3B3F47;
					padding: 6rpx 8rpx;
					color: #fff;
					border-radius: 16rpx 0rpx 0rpx 16rpx;
				}

				.right {
					padding: 4rpx 8rpx;
					color: #A5A5A5;
					border-radius: 0px 16rpx 16rpx 0px;
					opacity: 1;
					border: 2rpx solid #3B3F47;
					background-color: #fff;
				}

				.num1 {
					font-size: 28rpx;
					font-family: PingFang SC-常规体, PingFang SC;
					font-weight: normal;
					color: #9F9F9F;
					width: 118rpx;
					height: 54rpx;
					background: rgba(255, 255, 255, 0.8);
					border-radius: 10rpx;
					position: absolute;
					right: 32rpx;
					top: 32rpx;
				}


				.top_float {
					font-size: 24rpx;
					align-items: center;
					padding: 20rpx 26rpx;
					background: rgba(0, 0, 0, 0.5);
					border-radius: 40rpx;
					color: #fff;
					position: absolute;
					left: 160rpx;
					top: 40rpx;
					font-family: Tensentype MeiHeiJ;
				}


				.img {
					width: 100%;

					border-radius: 20rpx;
				}

				.information {
					padding: 40rpx 10rpx 24rpx 10rpx;

					font-size: 20rpx;
					font-family: Source Han Sans CN-Regular, Source Han Sans CN;
					font-weight: 400;
					color: #848484;

					.information_title {
						font-size: 28rpx;
						font-family: Segoe UI-Bold, Segoe UI;
						font-weight: bold;
						color: #282828;
					}

					.information_right {
						margin-top: 20rpx;
						background: #E3E3E3;
						border-radius: 14rpx;
						padding: 12rpx 15rpx;
						font-size: 24rpx;
						text-align: center;
					}

					.information_price {
						font-size: 40rpx;
						font-weight: bold;
						color: #282828;
					}

					.information_btn {
						padding: 0 15rpx;
						height: 54rpx;
						line-height: 54rpx;
						text-align: center;
						background: #FF8C19;
						box-shadow: -4rpx 4rpx 6rpx 0px rgba(255, 204.00000303983688, 0, 0.16862745583057404);
						border-radius: 28rpx;
						font-size: 20rpx;
						font-weight: bold;
						color: #FFFFFF;
						float: right;
					}

				}
			}
		}

		.jieshao {
			border: 1rpx solid #9F9F9F;
			width: 662rpx;
			min-height: 448rpx;
			padding: 44rpx 30rpx;
			box-sizing: border-box;
			margin: 0 auto;
			// background: url('@/static/xuxian.png') no-repeat;
			// background-size: contain ;


			.title {
				font-size: 28rpx;
				font-family: zcool-gdh-Medium, zcool-gdh;
				font-weight: 500;
				color: #3B3F47;

				image {
					width: 20rpx;
					height: 4rpx;

				}
			}

			.text {

				margin-top: 35rpx;
				font-size: 24rpx;
				font-family: PingFang SC-常规体, PingFang SC;
				font-weight: normal;
				color: #9F9F9F;
				line-height: 34px;
			}

		}

	}
</style>
